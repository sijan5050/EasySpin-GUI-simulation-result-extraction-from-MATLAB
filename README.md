# EasySpin-GUI-simulation-result-extraction-from-MATLAB
Scripts for  parameters, simulated data, original data, uncertainties, and file saves, all in one go.
%% ============================================================
%  CuTIM esfit post-processing: export, report, and save
%  Run AFTER exporting the GUI fit to the workspace via
%  "Fit parameter sets" -> export
%  ============================================================
clc;

% ---------- USER SETTINGS: EDIT THESE TWO LINES ----------
LABEL      = 'CuTIM_63Cu_21p_final';   % unique tag; nothing gets overwritten
resultVar  = 'result';                 % name you typed in the GUI export dialog
DTAFILE    = 'CuTIM(CH3CN).DTA';
% ---------------------------------------------------------

%% --- SECTION 0: fetch the exported result struct --------------------
if evalin('base','exist(''%s'',''var'')') == 0 %#ok<*EVLDOT>
end
if ~exist(resultVar,'var')
    if evalin('base',['exist(''' resultVar ''',''var'')'])
        R = evalin('base',resultVar);
    else
        error(['Variable "%s" not found. In the esfit GUI: Fit parameter sets ' ...
               '-> select row -> export -> name it "%s".'],resultVar,resultVar);
    end
else
    R = eval(resultVar);
end
fprintf('Loaded fit result from variable "%s".\n\n',resultVar);

%% --- SECTION 0b: EasySpin version / field-name check ----------------
% Field names have changed across EasySpin releases. Verify before trusting.
fprintf('--- EasySpin version & struct fields ---\n');
try, fprintf('EasySpin: %s\n', easyspin('version')); catch, fprintf('EasySpin version unavailable\n'); end
fprintf('Fields present in result struct:\n');
disp(fieldnames(R)');
% Common variants to watch for:
%   pnames    : older builds may store parameter names in R.pinfo (a struct array)
%   pfit      : may be pfit_full in some builds (full vector incl. fixed params)
%   ci95      : absent entirely in older versions -> use R.pstd (std devs) instead
%   argsfit   : may be called R.args or absent if fit was run command-line
% If a field below is missing, run  fieldnames(R)  and map manually.

has = @(f) isfield(R,f) && ~isempty(R.(f));

%% --- SECTION 1: RMSD and ci95 report --------------------------------
fprintf('\n===== FIT QUALITY =====\n');
if has('rmsd'), fprintf('RMSD          = %.6f\n', R.rmsd); end
if has('ssr'),  fprintf('SSR           = %.6g\n', R.ssr); end
if has('redchisquare'), fprintf('red. chi^2    = %.6g\n', R.redchisquare); end
if has('algorithm'), fprintf('Algorithm     = %s\n', R.algorithm); end

% parameter vector
if has('pfit'),          p = R.pfit(:);
elseif has('pfit_full'), p = R.pfit_full(:);
else, error('No pfit / pfit_full field found. Run fieldnames(R) and inspect.');
end

% parameter names
if has('pnames'),      nm = cellstr(R.pnames(:));
elseif isfield(R,'pinfo'), nm = {R.pinfo.name}';   % older EasySpin
else,                  nm = arrayfun(@(k)sprintf('p%02d',k),(1:numel(p))','uni',0);
end

% confidence intervals
ci95ok = has('ci95') && size(R.ci95,1)==numel(p);
if ci95ok
    lo = R.ci95(:,1); hi = R.ci95(:,2); halfw = (hi-lo)/2;
    fprintf('ci95          = present (%d parameters)\n', numel(p));
else
    lo = nan(size(p)); hi = lo; halfw = lo;
    fprintf(['ci95          = EMPTY.\n' ...
        '  Why: uncertainty quantification runs only AFTER natural convergence.\n' ...
        '  If you pressed "Stop fitting", it is skipped. Also, parameters pinned\n' ...
        '  at their bounds or strongly correlated (e.g. gStrain vs lwpp vs AStrain)\n' ...
        '  produce no valid interval. Fix: let the fit terminate on its own, and\n' ...
        '  hold degenerate broadening parameters fixed (omit them from Vary).\n']);
end

fprintf('\n%-20s %12s %12s %12s %12s\n','Parameter','Value','ci95 low','ci95 high','+/-');
for k = 1:numel(p)
    if ci95ok
        fprintf('%-20s %12.4f %12.4f %12.4f %12.4f\n',nm{k},p(k),lo(k),hi(k),halfw(k));
    else
        fprintf('%-20s %12.4f %12s %12s %12s\n',nm{k},p(k),'NA','NA','NA');
    end
end
fprintf(['\nNOTE: very large ci95 (hundreds of MHz on a ~35 MHz value) does NOT mean\n' ...
         'a bad fit. It means that parameter is correlated with others inside an\n' ...
         'unresolved spectral envelope and cannot be bounded individually.\n']);

%% --- SECTION 2: recover final Sys / Exp / Opt from argsfit ----------
Sys_fit = []; Exp_fit = []; Opt_fit = [];
if has('argsfit')
    A = R.argsfit;
    if ~iscell(A), A = {A}; end
    for k = 1:numel(A)
        s = A{k};
        if isfield(s,'g') || isfield(s,'Nucs'), Sys_fit = s; end
        if isfield(s,'mwFreq'),                 Exp_fit = s; end
        if isfield(s,'Method') || isfield(s,'GridSize'), Opt_fit = s; end
    end
else
    warning(['No argsfit field. If you fit from the command line with an output ' ...
             'argument, rebuild Sys manually from the pfit values above.']);
end

fprintf('\n===== FINAL SPIN SYSTEM =====\n');
if ~isempty(Sys_fit)
    if isfield(Sys_fit,'Nucs'), fprintf('Nucs = %s\n',Sys_fit.Nucs); end
    if isfield(Sys_fit,'g')
        fprintf('g    = [%s]\n', sprintf('%.5f ',Sys_fit.g));
        fprintf('g_iso= %.5f\n', mean(Sys_fit.g));
    end
    if isfield(Sys_fit,'A')
        MHz2cm = 1e4/29979.2458;   % MHz -> 1e-4 cm^-1
        fprintf('\nA tensors (MHz):\n');
        for r = 1:size(Sys_fit.A,1)
            fprintf('  row %d: %9.3f %9.3f %9.3f   (a_iso = %8.3f MHz)\n', ...
                r, Sys_fit.A(r,:), mean(Sys_fit.A(r,:)));
        end
        fprintf('\nA_par (row 1, z) = %.3f MHz = %.2f x1e-4 cm^-1\n', ...
            Sys_fit.A(1,3), Sys_fit.A(1,3)*MHz2cm);
        if size(Sys_fit.A,1) >= 5
            eqiso = mean(mean(Sys_fit.A(2:5,:)));
            fprintf('equatorial N a_iso (avg of rows 2-5) = %.2f MHz\n', eqiso);
        end
        if size(Sys_fit.A,1) >= 6
            fprintf('axial N a_iso (row 6)                = %.2f MHz\n', mean(Sys_fit.A(6,:)));
        end
    end
    for f = {'lwpp','gStrain','AStrain'}
        if isfield(Sys_fit,f{1})
            fprintf('%-8s = [%s]\n', f{1}, sprintf('%.5f ',Sys_fit.(f{1})));
        end
    end
end
if ~isempty(Exp_fit)
    fprintf('\nExp: mwFreq = %.4f GHz | Range = [%.2f %.2f] | nPoints = %d\n', ...
        Exp_fit.mwFreq, Exp_fit.Range(1), Exp_fit.Range(2), Exp_fit.nPoints);
end
if ~isempty(Opt_fit)
    if isfield(Opt_fit,'Method'),   fprintf('Opt: Method = %s\n',Opt_fit.Method); end
    if isfield(Opt_fit,'GridSize'), fprintf('Opt: GridSize = %d\n',Opt_fit.GridSize); end
end

%% --- SECTION 3: reload experimental data ----------------------------
[x,y] = eprload(DTAFILE);
if iscell(x), x = x{1}; end
x = x(:); y = real(y(:));            % x AS-IS (Gauss), per your choice

simfit = R.fit(:);
if numel(simfit) ~= numel(y)
    error('Length mismatch: fit has %d points, data has %d. Wrong .DTA file?', ...
        numel(simfit), numel(y));
end

% --- sanity check: does the x axis match the axis used during fitting? ---
if ~isempty(Exp_fit)
    ratio = range(x) / range(Exp_fit.Range);
    if ratio > 5 && ratio < 20
        fprintf(['\n*** NOTE: your x axis spans %.1f-%.1f (Gauss), while the fit was run\n' ...
                 '    on Exp.Range = [%.1f %.1f] (mT). Same data, factor-10 unit difference.\n' ...
                 '    The exported file below uses GAUSS, consistent with your T1/T2 tables.\n'], ...
                 min(x),max(x),Exp_fit.Range(1),Exp_fit.Range(2));
    end
end

% residuals computed directly (avoids EasySpin's sign convention ambiguity)
resid = y - simfit;
if has('residuals') && numel(R.residuals)==numel(resid)
    d = max(abs(abs(R.residuals(:)) - abs(resid)));
    fprintf('Residual cross-check vs R.residuals: max |diff| = %.3g\n', d);
end

%% --- SECTION 4: 4-column spectrum file for KaleidaGraph -------------
f1 = sprintf('%s_spectrum.txt',LABEL);
fid = fopen(f1,'w');
fprintf(fid,'Field_G\tExperimental\tSimulated_Fit\tResiduals\n');
fprintf(fid,'%.4f\t%.6e\t%.6e\t%.6e\n',[x,y,simfit,resid].');
fclose(fid);

%% --- SECTION 5: parameter table file --------------------------------
f2 = sprintf('%s_parameters.txt',LABEL);
fid = fopen(f2,'w');
fprintf(fid,'Parameter\tValue\tci95_lower\tci95_upper\n');
for k = 1:numel(p)
    if ci95ok
        fprintf(fid,'%s\t%.6f\t%.6f\t%.6f\n',nm{k},p(k),lo(k),hi(k));
    else
        fprintf(fid,'%s\t%.6f\tNA\tNA\n',nm{k},p(k));
    end
end
if has('rmsd'), fprintf(fid,'RMSD\t%.6f\tNA\tNA\n',R.rmsd); end
fclose(fid);

%% --- SECTION 6: single .mat archive ---------------------------------
f3 = sprintf('%s_all.mat',LABEL);
save(f3,'x','y','simfit','resid','R','Sys_fit','Exp_fit','Opt_fit','LABEL','DTAFILE');

%% --- SECTION 7: confirm ---------------------------------------------
fprintf('\n===== SAVED =====\n');
fprintf('Directory: %s\n', pwd);
for f = {f1,f2,f3}
    d = dir(f{1});
    if isempty(d), fprintf('  !! MISSING: %s\n',f{1});
    else, fprintf('  %-42s %8.1f kB\n', d.name, d.bytes/1024);
    end
end
fprintf('\nKaleidaGraph: open %s -> Tab delimited -> "Read titles" ON.\n',f1);
