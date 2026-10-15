# Senior-Design-
Our MATLAB code to create our gait app :) 
classdef Final_Gait_Lab_App_1 < matlab.apps.AppBase

    % Properties that correspond to app components
    properties (Access = public)
        UIFigure        matlab.ui.Figure
        TabGroup        matlab.ui.container.TabGroup
        Tab             matlab.ui.container.Tab
        CheckBox        matlab.ui.control.CheckBox
        DropDown3       matlab.ui.control.DropDown
        DropDown3Label  matlab.ui.control.Label
        DropDown2       matlab.ui.control.DropDown
        DropDown2Label  matlab.ui.control.Label
        DropDown        matlab.ui.control.DropDown
        DropDownLabel   matlab.ui.control.Label
        UITable         matlab.ui.control.Table
        Button3         matlab.ui.control.Button
        Button2         matlab.ui.control.Button
        Button          matlab.ui.control.Button
        Tree2           matlab.ui.container.CheckBoxTree
        Node_2          matlab.ui.container.TreeNode
        Node2_2         matlab.ui.container.TreeNode
        Node3_2         matlab.ui.container.TreeNode
        Node4_2         matlab.ui.container.TreeNode
        Tree            matlab.ui.container.CheckBoxTree
        Node            matlab.ui.container.TreeNode
        Node2           matlab.ui.container.TreeNode
        Node3           matlab.ui.container.TreeNode
        Node4           matlab.ui.container.TreeNode
        Label4          matlab.ui.control.Label
        Label3          matlab.ui.control.Label
        Tree3           matlab.ui.container.CheckBoxTree
        Node_3          matlab.ui.container.TreeNode
        Node2_3         matlab.ui.container.TreeNode
        Node3_3         matlab.ui.container.TreeNode
        Node4_3         matlab.ui.container.TreeNode
        Label2          matlab.ui.control.Label
        Label           matlab.ui.control.Label
        UIAxes3         matlab.ui.control.UIAxes
        Tab2            matlab.ui.container.Tab
        DropDown8       matlab.ui.control.DropDown
        DropDown8Label  matlab.ui.control.Label
        DropDown7       matlab.ui.control.DropDown
        DropDown7Label  matlab.ui.control.Label
        Tree4           matlab.ui.container.CheckBoxTree
        Node_4          matlab.ui.container.TreeNode
        Node2_4         matlab.ui.container.TreeNode
        Node3_4         matlab.ui.container.TreeNode
        Node4_4         matlab.ui.container.TreeNode
        Tree5           matlab.ui.container.CheckBoxTree
        Node_5          matlab.ui.container.TreeNode
        Node2_5         matlab.ui.container.TreeNode
        Node3_5         matlab.ui.container.TreeNode
        Node4_5         matlab.ui.container.TreeNode
        DropDown6       matlab.ui.control.DropDown
        DropDown6Label  matlab.ui.control.Label
        DropDown5       matlab.ui.control.DropDown
        DropDown5Label  matlab.ui.control.Label
        DropDown4       matlab.ui.control.DropDown
        DropDown4Label  matlab.ui.control.Label
        CheckBox2       matlab.ui.control.CheckBox
        UITable2        matlab.ui.control.Table
        CheckBox3       matlab.ui.control.CheckBox
        Button7         matlab.ui.control.Button
        Button6         matlab.ui.control.Button
        Button5         matlab.ui.control.Button
        Button4         matlab.ui.control.Button
        Label7          matlab.ui.control.Label
        Label6          matlab.ui.control.Label
        Label5          matlab.ui.control.Label
        UIAxes2         matlab.ui.control.UIAxes
    end


        properties (Access = private)
                %% Section 2:
                % Assigning variables to each property
                % Stores imported Kinovea and OpenCap data
                T
                OTrials

                % Stores folder locations used by the app
                Home_Directory
                ODefault

                % Layout sections for the Kinovea and OpenCap interfaces
                MainGrid
                KGrid
                KLeftGrid
                KRightGrid
                OGrid
                OLeftGrid
                OButtonGrid
                ORightGrid

                % Kinovea interface components
                KinoveaTab
                KSelectLabel
                KSubjectLabel
                KSubjectTree
                KTrialLabel
                KTrialTree
                KPointLabel
                KPointTree
                KSignalLabel
                KSignalDropDown
                KPlotTypeLabel
                KPlotTypeDropDown
                KXAxisLabel
                KXAxisDropDown
                KMeanCheckBox
                KOpenFolderButton
                KExportButton
                KClearButton
                KAxes
                KTable

                % OpenCap interface components
                OpenCapTab
                OOpenZipButton
                OOpenFolderButton
                OFolderLabel
                OSourceLabel
                OSourceDropDown
                OSubjectLabel
                OSubjectTree
                OTrialLabel
                OTrialTree
                OJointLabel
                OJointDropDown
                OSmoothLabel
                OSmoothDropDown
                OXAxisLabel
                OXAxisDropDown
                OMeanCheckBox
                OToeOffCheckBox
                OEventLabel
                OEventDropDown
                OExportPlotButton
                OExportTableButton
                OAxes
                OTable

            end
    
    methods (Access = private)
        
        %% Section 3:
        % Links the generic Design View components to clear Kinovea and OpenCap names
        function setupApp(app)
            app.UIFigure.Name = 'Gait Data Viewer (Kinovea + OpenCap)';
            app.KinoveaTab = app.Tab;
            app.KSelectLabel = app.Label;
            app.KSubjectLabel = app.Label2;
            app.KSubjectTree = app.Tree;
            app.KTrialLabel = app.Label3;
            app.KTrialTree = app.Tree2;
            app.KPointLabel = app.Label4;
            app.KPointTree = app.Tree3;
            app.KSignalLabel = app.DropDownLabel;
            app.KSignalDropDown = app.DropDown;
            app.KPlotTypeLabel = app.DropDown2Label;
            app.KPlotTypeDropDown = app.DropDown2;
            app.KXAxisLabel = app.DropDown3Label;
            app.KXAxisDropDown = app.DropDown3;
            app.KMeanCheckBox = app.CheckBox;
            app.KOpenFolderButton = app.Button;
            app.KExportButton = app.Button2;
            app.KClearButton = app.Button3;
            app.KAxes = app.UIAxes3;
            app.KTable = app.UITable;
            app.OpenCapTab = app.Tab2;
            app.OOpenZipButton = app.Button4;
            app.OOpenFolderButton = app.Button5;
            app.OFolderLabel = app.Label5;
            app.OSourceLabel = app.DropDown4Label;
            app.OSourceDropDown = app.DropDown4;
            app.OSubjectLabel = app.Label6;
            app.OSubjectTree = app.Tree4;
            app.OTrialLabel = app.Label7;
            app.OTrialTree = app.Tree5;
            app.OJointLabel = app.DropDown5Label;
            app.OJointDropDown = app.DropDown5;
            % Unused b/c we do not have the correct filtering toolbox left,
            % Possible question for sponsor we want to add a Butterworth
            % Second order filter
            app.OSmoothLabel = app.DropDown6Label;
            app.OSmoothDropDown = app.DropDown6;
            app.OXAxisLabel = app.DropDown7Label;
            app.OXAxisDropDown = app.DropDown7;
            app.OMeanCheckBox = app.CheckBox2;
            app.OToeOffCheckBox = app.CheckBox3;
            app.OEventLabel = app.DropDown8Label;
            app.OEventDropDown = app.DropDown8;
            app.OExportPlotButton = app.Button6;
            app.OExportTableButton = app.Button7;
            app.OAxes = app.UIAxes2;
            app.OTable = app.UITable2;

            % Set the app window size
            app.UIFigure.Position(3:4) = [1150 740];     % open at a usable size
            % Setting labels
            set([app.KSignalLabel app.KPlotTypeLabel app.KXAxisLabel app.OSourceLabel app.OJointLabel app.OSmoothLabel app.OXAxisLabel app.OEventLabel],'HorizontalAlignment','left');
            % Note smooth label unused b/c we do not. currently have
            % filtering

            %% Section 4
            % Build the main app layout and place the Kinovea and OpenCap tabs inside it
            app.MainGrid = uigridlayout(app.UIFigure,[1 1]);
            % Main grid creates the main layout of the app
            app.MainGrid.RowHeight = {'1x'}; app.MainGrid.ColumnWidth = {'1x'};
            app.MainGrid.Padding = [0 0 0 0];
            app.TabGroup.Parent = app.MainGrid;  place(app,app.TabGroup,1,1);
            app.KinoveaTab.Parent = app.TabGroup;  app.KinoveaTab.Title = 'Kinovea (CSV)';
            app.OpenCapTab.Parent = app.TabGroup;  app.OpenCapTab.Title = 'OpenCap (.mot + .trc)';

            %% Section 5
            % Set up the Kinovea tab layout

            % Split the Kinovea tab into a left and right side
            app.KGrid = uigridlayout(app.KinoveaTab,[1 2]);
            app.KGrid.RowHeight = {'1x'};
            app.KGrid.ColumnWidth = {300,'1x'};

            % Create the left side for controls and the right side for graph/table
            app.KLeftGrid  = uigridlayout(app.KGrid,[17 1]);
            place(app,app.KLeftGrid,1,1);
            app.KRightGrid = uigridlayout(app.KGrid,[2 1]);

            % Put the graph on the right side of the app
            place(app,app.KRightGrid,1,2);
            app.KLeftGrid.ColumnWidth = {'1x'};

            % Set the height of rows on left side (determined size via
            % trial and error)
            app.KLeftGrid.RowHeight = ...
            {22,20,90,20,90,20,110,20,26,20,26,20,26,22,30,30,30};

            % Add small spacing and allow scrolling (allows users to choose
            % between different selections)
            app.KLeftGrid.RowSpacing = 4;
            app.KLeftGrid.Scrollable = 'on';

            % List all controls that go on the left side (naming)
            kLeft = {app.KSelectLabel, app.KSubjectLabel, app.KSubjectTree, ...
                app.KTrialLabel, app.KTrialTree, app.KPointLabel, ...
                app.KPointTree, app.KSignalLabel, app.KSignalDropDown, ...
                app.KPlotTypeLabel, app.KPlotTypeDropDown, ...
                app.KXAxisLabel, app.KXAxisDropDown, app.KMeanCheckBox, ...
                app.KOpenFolderButton, app.KExportButton, app.KClearButton};

            % Place each control into its own row
            % Cycles through kLeft and assigns our label to each tab (for
            % loop)

            for r = 1:numel(kLeft)
                kLeft{r}.Parent = app.KLeftGrid;
                place(app,kLeft{r},r,1);
            end

            % Make the graph larger than the table
            app.KRightGrid.RowHeight = {'2x','1x'};
            % Assigns the graph to be larger by a scale of two
            app.KRightGrid.ColumnWidth = {'1x'};
            % Adds space around the graph
            app.KRightGrid.Padding = [0 0 0 0];

            % Put the graph on top and the table underneath
            app.KAxes.Parent = app.KRightGrid; % Graph 
            place(app,app.KAxes,1,1);

            app.KTable.Parent = app.KRightGrid; % Table
            place(app,app.KTable,2,1);

            %% Section 6
            % OpenCap tab

            % Split the OpenCap tab into a left and right side
            app.OGrid = uigridlayout(app.OpenCapTab,[1 2]);
            app.OGrid.RowHeight = {'1x'};
            app.OGrid.ColumnWidth = {270,'1x'};

            % Create the left side for controls and the right side for graph/table
            app.OLeftGrid = uigridlayout(app.OGrid,[21 1]);
            place(app,app.OLeftGrid,1,1);

            app.ORightGrid = uigridlayout(app.OGrid,[2 1]);
            place(app,app.ORightGrid,1,2);

            % Create a small button area at the bottom of the left side
            app.OButtonGrid = uigridlayout(app.OLeftGrid,[1 2]);

            % Set the width of the left-side controls
            app.OLeftGrid.ColumnWidth = {'1x'};

            % Set the height of each row on the left side
            app.OLeftGrid.RowHeight = {30,22,20,26,20,'1x',20,'1.3x',20,26,20,26,20,26,22,22,20,26,30,30};

            % Add small spacing and allow scrolling between selections
            app.OLeftGrid.RowSpacing = 4;
            app.OLeftGrid.Scrollable = 'on';

            % List all controls that go on the left side
            oLeft = {app.OButtonGrid, app.OFolderLabel, app.OSourceLabel, app.OSourceDropDown, ...
                app.OSubjectLabel, app.OSubjectTree, app.OTrialLabel, app.OTrialTree, ...
                app.OJointLabel, app.OJointDropDown, app.OSmoothLabel, app.OSmoothDropDown, ...
                app.OXAxisLabel, app.OXAxisDropDown, app.OMeanCheckBox, ...
                app.OToeOffCheckBox, app.OEventLabel, app.OEventDropDown, ...
                app.OExportPlotButton, app.OExportTableButton};

            % Place each control into its own row
            for r = 1:numel(oLeft)
                oLeft{r}.Parent = app.OLeftGrid;
                place(app,oLeft{r},r,1);
            end

            % Set up the two buttons at the top
            app.OButtonGrid.RowHeight = {'1x'};
            app.OButtonGrid.ColumnWidth = {'1x','1x'};
            app.OButtonGrid.Padding = [0 0 0 0];
            app.OButtonGrid.ColumnSpacing = 4;

            % Place the ZIP and folder buttons beside each other
            app.OOpenZipButton.Parent = app.OButtonGrid;
            place(app,app.OOpenZipButton,1,1);

            app.OOpenFolderButton.Parent = app.OButtonGrid;
            place(app,app.OOpenFolderButton,1,2);

            % Make the graph larger than the table
            app.ORightGrid.RowHeight = {'2x','1x'};
            app.ORightGrid.ColumnWidth = {'1x'};

            % Remove extra space around the graph and table
            app.ORightGrid.Padding = [0 0 0 0];

            % Put the graph on top and the table underneath
            app.OAxes.Parent = app.ORightGrid;
            place(app,app.OAxes,1,1);

            app.OTable.Parent = app.ORightGrid;
            place(app,app.OTable,2,1);

            %% Section 7
            % Labeling the code names to the visual app names (Kinovea)
            app.KSelectLabel.Text = 'SELECT DATA'; app.KSelectLabel.FontWeight = 'bold';
            app.KSubjectLabel.Text = 'Subject';
            app.KTrialLabel.Text = 'Trial';
            app.KPointLabel.Text = 'Point / angle (what was tracked)';
            app.KSignalLabel.Text = 'Signal';
            app.KSignalDropDown.Items = {'Knee angle (deg)','Angular velocity (deg/s)', ...
                'Horizontal position (units)','Vertical position (units)','Linear velocity (units/s)'};
            app.KPlotTypeLabel.Text = 'Plot type';
            app.KPlotTypeDropDown.Items = {'Line','Scatter','Bar (mean by subject)','Histogram'};
            app.KXAxisLabel.Text = 'X axis';
            app.KXAxisDropDown.Items = {'Gait cycle (0-100%, heel strike to heel strike)','Time (ms)'};
            app.KMeanCheckBox.Text = 'Show mean of trials (gait cycle)'; app.KMeanCheckBox.Value = true;
            app.KOpenFolderButton.Text = 'Open folder';
            app.KExportButton.Text = 'Export CSV';
            app.KClearButton.Text = 'Clear all data';

            % Labeling the code names to the visual app names (Open Cap)
            app.OOpenZipButton.Text = 'Open zip...';
            app.OOpenFolderButton.Text = 'Open folder...';
            app.OFolderLabel.Text = 'No data loaded'; app.OFolderLabel.FontAngle = 'italic';
            app.OSourceLabel.Text = 'Data source'; app.OSourceLabel.FontWeight = 'bold';
            app.OSourceDropDown.Items = {'(load data)'};
            app.OSubjectLabel.Text = 'Subject'; app.OSubjectLabel.FontWeight = 'bold';
            app.OTrialLabel.Text = 'Trial'; app.OTrialLabel.FontWeight = 'bold';
            app.OJointLabel.Text = 'Joint / coordinate'; app.OJointLabel.FontWeight = 'bold';
            app.OJointDropDown.Items = {'(load data)'};
            app.OSmoothLabel.Text = 'Smoothing'; app.OSmoothLabel.FontWeight = 'bold';
            % app.OSmoothDropDown.Items = {'None','Moving average','Savitzky-Golay'};
            app.OXAxisLabel.Text = 'X axis / normalization'; app.OXAxisLabel.FontWeight = 'bold';
            app.OXAxisDropDown.Items = {'Gait cycle (heel strike to heel strike)', ...
                                        'Percent of trial (0-100%)','Time (s)'};
            app.OMeanCheckBox.Text = 'Show mean of selected trials'; app.OMeanCheckBox.Value = true;
            app.OToeOffCheckBox.Text = 'Show toe-off (stance | swing)'; app.OToeOffCheckBox.Value = true;
            app.OEventLabel.Text = 'Mark event'; app.OEventLabel.FontWeight = 'bold';
            app.OEventDropDown.Items = {'None','Peak (max)','Trough (min)','Both'};
            app.OEventDropDown.Value = 'Peak (max)';
            app.OExportPlotButton.Text = 'Export plot...';
            app.OExportTableButton.Text = 'Export table (CSV)...';
            
            %% Section 8
            % Connect buttons and dropdowns to the functions they should run

            % Refresh the Kinovea graph/table when a selection changes
            app.KSignalDropDown.ValueChangedFcn   = @(~,~) kRefresh(app);
            app.KPlotTypeDropDown.ValueChangedFcn = @(~,~) kRefresh(app);
            app.KXAxisDropDown.ValueChangedFcn    = @(~,~) kRefresh(app);
            app.KMeanCheckBox.ValueChangedFcn     = @(~,~) kRefresh(app);

            % Run the correct Kinovea function when a button is pressed
            app.KOpenFolderButton.ButtonPushedFcn = @(~,~) kOpenFolder(app);
            app.KExportButton.ButtonPushedFcn     = @(~,~) kSaveCSV(app);
            app.KClearButton.ButtonPushedFcn      = @(~,~) kClear(app);

            % Refresh when the user selects something in the Kinovea trees
            treeInit(app, app.KSubjectTree, @() kRefresh(app));
            treeInit(app, app.KTrialTree,   @() kRefresh(app));
            treeInit(app, app.KPointTree,   @() kRefresh(app));

            % Run the correct OpenCap function when buttons are pressed
            app.OOpenZipButton.ButtonPushedFcn    = @(~,~) oZipPushed(app);
            app.OOpenFolderButton.ButtonPushedFcn = @(~,~) oFolderPushed(app);

            % Update the OpenCap graph/table when a selection changes
            app.OSourceDropDown.ValueChangedFcn = @(~,~) oUpdate(app);
            app.OJointDropDown.ValueChangedFcn  = @(~,~) oUpdate(app);
            app.OSmoothDropDown.ValueChangedFcn = @(~,~) oUpdate(app);
            app.OXAxisDropDown.ValueChangedFcn  = @(~,~) oUpdate(app);
            app.OMeanCheckBox.ValueChangedFcn   = @(~,~) oUpdate(app);
            app.OToeOffCheckBox.ValueChangedFcn = @(~,~) oUpdate(app);
            app.OEventDropDown.ValueChangedFcn  = @(~,~) oUpdate(app);

            % Export OpenCap results when buttons are pressed
            app.OExportPlotButton.ButtonPushedFcn  = @(~,~) oExportPlot(app);
            app.OExportTableButton.ButtonPushedFcn = @(~,~) oExportTable(app);

            % Update when the user selects a subject or trial
            treeInit(app, app.OSubjectTree, @() oUpdate(app));
            treeInit(app, app.OTrialTree,   @() oUpdate(app));
            
            %% Section 9
            % Set up data storage and load default OpenCap data

            app.T = table(strings(0,1), zeros(0,1), strings(0,1), strings(0,1), zeros(0,1), ... % Creates empty data table
                zeros(0,1), zeros(0,1), zeros(0,1), zeros(0,1), zeros(0,1), ... % Adds empty numeric columns
                'VariableNames', {'Subject','Trial','Point','Kind','Time_ms', ... % Names the first table columns
                'Angle','AngVel','X','Y','LinVel'}); % Names the remaining columns

            app.OTrials = struct('name',{},'subject',{},'trial',{},'source',{},'names',{}, ... % Creates empty OpenCap trial storage
                'data',{},'ev',{}); % Stores trial data and events

            app.Home_Directory = getenv('USERPROFILE'); % Finds the user's home folder

            if isempty(app.Home_Directory), app.Home_Directory = getenv('HOME'); end % Uses Mac/Linux home folder if needed
            % Created on Mac but will make compatible for Windows

            app.ODefault = fullfile(app.Home_Directory,'Downloads','OpenCap_MATLAB_Data'); % Creates default OpenCap folder path

            kRefresh(app); % Refreshes Kinovea tab

            oUpdate(app); % Refreshes OpenCap tab

            if isfolder(app.ODefault), oLoadFolder(app, app.ODefault, app.ODefault, true); end % Loads OpenCap folder if it exists

        end % Ends the startup function

        % puts a component in a row/column of the grid it sits in
        function place(~, c, r, col)
            c.Layout.Row = r; c.Layout.Column = col;
        end

        %% Section 10
        % CHECKLIST TREES

        function treeInit(app, tr, onChange) % Sets up the checklist tree
            delete(tr.Children); % Removes sample tree items
            root = uitreenode(tr,'Text','Select all'); % Creates the Select all option
            tr.UserData = struct('Root',root,'Items',{{}},'OnChange',{onChange}); % Stores tree information
            treePopulate(app, tr, {}, {}); % Starts the tree empty
            tr.CheckedNodesChangedFcn = @(~,~) onChange(); % Updates app when selection changes
        end

        function treePopulate(~, tr, items, sel) % Fills the tree with items
            st = tr.UserData; % Gets saved tree information
            delete(st.Root.Children); % Removes old items
            nodes = cell(1,numel(items)); % Creates storage for new items
            for k = 1:numel(items) % Loops through each item
                nodes{k} = uitreenode(st.Root,'Text',items{k}); % Adds item to tree
            end
            expand(st.Root); % Opens the tree
            on = ismember(items,sel); % Finds selected items
            if isempty(items) || ~any(on) % Checks if nothing is selected
                tr.CheckedNodes = []; % Leaves all boxes unchecked
            else
                chk = [nodes{on}]; % Gets selected nodes
                if all(on), chk = [st.Root, chk]; end % Checks Select all if everything is selected
                tr.CheckedNodes = chk; % Applies checked boxes
            end
            st.Items = items; % Saves current items
            tr.UserData = st; % Saves updated tree information
        end

        function sel = treeGetSel(~, tr) % Gets the selected tree items
            kids = tr.UserData.Root.Children; % Gets all tree items
            cn = tr.CheckedNodes; % Gets checked items
            sel = {}; % Creates empty selected list
            for k = 1:numel(kids) % Loops through each item
                if any(kids(k) == cn), sel{end+1} = kids(k).Text; end %#ok<AGROW> % Saves checked item names
            end
        end

        function treeSync(app, tr, items) % Updates tree when new items are loaded
            old = tr.UserData.Items; % Gets old items
            if isequal(items, old), return, end % Stops if nothing changed
            keep = intersect(string(treeGetSel(app,tr)), string(items), 'stable'); % Keeps old selections
            added = setdiff(string(items), string(old), 'stable'); % Finds new items
            sel = cellstr([keep(:); added(:)])'; % Combines old and new selections
            treePopulate(app, tr, items, sel); % Rebuilds the tree
        end

        %% Section 11
        % Opens a folder and loads all Kinovea CSV files inside it
        function kOpenFolder(app)
            % Opens a window so the user can choose a folder
            d = uigetdir(pwd,'Select the folder with the Kinovea CSV files');
            % Brings the app window back to the front
            figure(app.UIFigure);
            % Stops the function if the user presses Cancel
            if isequal(d,0), return, end
            % Finds all CSV files in the selected folder and its subfolders
            files = dir(fullfile(d,'**','*.csv'));
            % Shows a warning if no CSV files were found
            if isempty(files)
                uialert(app.UIFigure,'No .csv files were found in that folder.','Nothing to load');
                return
            end
            % Creates an empty list to store files that fail to load
            problems = strings(0,1);
            % Goes through each CSV file one at a time
            for k = 1:numel(files)
                % Gets the name of the folder containing the current file
                [~,folderName] = fileparts(files(k).folder);
                try
                    % Sends the file to kAddFile so it can be loaded into the app
                    kAddFile(app,fullfile(files(k).folder,files(k).name),files(k).name,string(folderName));
                catch err
                    % Saves the file name and error message if loading fails
                    problems(end+1,1) = string(files(k).name) + ": " + string(err.message);
                end
            end
            % Refreshes the Kinovea tab after all files are loaded
            kRefresh(app);
            % Shows a warning if any files could not be loaded
            if ~isempty(problems)
                uialert(app.UIFigure,strjoin(problems,newline),'Some files could not be loaded');
            end
        end

        %% Section 12
 % Reads one Kinovea CSV and organizes it for the app
function kAddFile(app,path,fname,folderSubj)
    % Reads the CSV and keeps original column names
    N = readtable(path,'VariableNamingRule','preserve');
    % Makes sure the file has enough columns
    if width(N) < 2, error('Needs a time column plus at least one data column.'); end
    % Gets the column names
    colNames = string(N.Properties.VariableNames);
    % Makes column names lowercase for easier searching
    low = lower(colNames);
    % Gets the file name without the extension
    [~,nm] = fileparts(fname);

    % Looks for a subject number in the file name
    tok = regexpi(nm,'(?:subject|subj|sub)[\s_-]*(\d+)','tokens','once');
    % Uses the subject number or folder name
    if ~isempty(tok), subj = "Subject " + tok{1}; else, subj = folderSubj; end

    % Looks for a trial number in the file name
    tok = regexpi(nm,'trial[\s_-]*(\d+)','tokens','once');
    % Checks for a number at the end if trial is not labeled
    if isempty(tok), tok = regexp(nm,'(\d+)\D*$','tokens','once'); end
    % Creates a new trial number if none was found
    if isempty(tok)
        trial = numel(unique(app.T.Trial(app.T.Subject == subj))) + 1;
    else
        % Uses the trial number found in the file name
        trial = str2double(tok{1});
    end

    % Finds the time column
    ti = find(contains(low,'time'),1);
    % Uses the first column if time is not labeled
    if isempty(ti), ti = 1; end
    % Converts the time column to numbers
    tRaw = kToNum(app,N{:,ti});
    % Gets all columns except time
    others = setdiff(1:width(N),ti,'stable');
    % Removes estimated-value columns
    others = others(~contains(low(others),'estimat'));

    % Finds angle columns
    ai = others(contains(low(others),'angle'));
    % Finds velocity or speed columns
    vi = others(contains(low(others),'speed') | contains(low(others),'velocity'));
    % Makes the file name lowercase
    lowName = lower(nm); yi = [];

    % Determines what type of Kinovea file this is
    if ~isempty(ai)
        kind = "angle";
        cols = ai;
    elseif ~isempty(vi)
        kind = "velocity";
        cols = vi;
    elseif contains(lowName,'horiz')
        kind = "horizontal";
        cols = others;
    elseif contains(lowName,'vert')
        kind = "vertical";
        cols = others;
    else
        % Treats the file as X and Y position data
        kind = "xy";
        % Finds the X column
        xi = others(find(endsWith(low(others),'x'),1));
        % Finds the Y column
        yi = others(find(endsWith(low(others),'y'),1));
        % Uses the first column if X is not labeled
        if isempty(xi), xi = others(1); end
        % Uses another column if Y is not labeled
        if isempty(yi) && numel(others) >= 2, yi = others(find(others ~= xi,1)); end
        % Starts with the X column
        cols = xi;
    end

    % Counts how many usable data sets are added
    added = 0;

    % Goes through each selected data column
    for c = cols
        % Gets the current column name
        pt = colNames(c);
        % Converts the current column to numbers
        [tm,v] = kCleanCol(app,tRaw,kToNum(app,N{:,c}));
        % Continues only if enough valid data exists
        if numel(tm) < 2, continue, end
        % Creates an empty (NaN) column for values this file does not have
        namCol = NaN(size(tm));

        % Handles the data based on its type
        switch kind

            % Processes angle data
            case "angle"
                % Removes large angle jumps
                an = rad2deg(unwrap(deg2rad(v)));
                % Calculates angular velocity (deg/s)
                av = gradient(an,tm/1000);
                % Stores the angle data
                kReplaceRows(app,subj,trial,pt,"angle",tm,an,av,namCol,namCol,namCol);

            % Processes velocity data
            case "velocity"
                % Stores velocity data
                kReplaceRows(app,subj,trial,pt,"velocity",tm,namCol,namCol,namCol,namCol,v);

            % Processes horizontal position data
            case "horizontal"
                % Stores the data as X position
                kMergePos(app,subj,trial,pt,tm,v,'x');

            % Processes vertical position data
            case "vertical"
                % Stores the data as Y position
                kMergePos(app,subj,trial,pt,tm,v,'y');

            % Processes X and Y position data
            case "xy"
                % Starts with the current point name
                pt = "Point";
                % Stores the X position data
                kMergePos(app,subj,trial,pt,tm,v,'x');
                % Checks if a Y column exists
                if ~isempty(yi)
                    % Cleans the Y column
                    [ty,y] = kCleanCol(app,tRaw,kToNum(app,N{:,yi}));
                    % Stores the Y position data
                    kMergePos(app,subj,trial,pt,ty,y,'y');
                end
        end

        % Increases the count of successfully added data
        added = added + 1;
    end

    % Stops if no usable numeric data was found
    if added == 0, error('No usable numeric data found.'); end
end

% Converts imported values into numeric values
function v = kToNum(~,v)
    % Keeps numeric data as numbers or converts text into numbers
    if isnumeric(v), v = double(v); else, v = str2double(string(v)); end
end
        %% Section 13
% Cleans data, updates rows, and combines X/Y position data

function [t,v] = kCleanCol(~,t,v)
    % Removes missing values
    keep = ~isnan(t) & ~isnan(v);
    t = t(keep); v = v(keep);
    % Removes duplicate times
    [t,iu] = unique(t);
    v = v(iu);
end

function kReplaceRows(app,subj,trial,pt,kind,tm,an,av,X,Y,lv)
    % Replaces existing matching data
    same = app.T.Subject == subj & app.T.Trial == trial & app.T.Point == pt & app.T.Kind == kind;
    app.T(same,:) = [];
    kAddRows(app,subj,trial,pt,kind,tm,an,av,X,Y,lv);
end

function kAddRows(app,subj,trial,pt,kind,tm,an,av,X,Y,lv)
    % Adds new data to the main table
    n = numel(tm);
    app.T = [app.T; table(repmat(subj,n,1),repmat(trial,n,1),repmat(pt,n,1),...
        repmat(kind,n,1),tm(:),an(:),av(:),X(:),Y(:),lv(:),...
        'VariableNames',app.T.Properties.VariableNames)];
end

function kMergePos(app,subj,trial,pt,tm,v,dirn)
    % Combines X and Y position data
    same = app.T.Subject == subj & app.T.Trial == trial & app.T.Point == pt & app.T.Kind == "position";
    old = app.T(same,:);
    app.T(same,:) = [];
    tAll = union(old.Time_ms,tm);
    X = NaN(size(tAll)); Y = NaN(size(tAll));

    % Keeps old position values
    [~,io] = ismember(old.Time_ms,tAll);
    X(io) = old.X; Y(io) = old.Y;

    % Adds new X or Y values
    [~,in] = ismember(tm,tAll);
    if dirn == 'x', X(in) = v; else, Y(in) = v; end

    % Calculates velocity
    s = tAll/1000;
    dx = 0; dy = 0;
    if sum(~isnan(X)) >= 2, dx = gradient(X,s); end
    if sum(~isnan(Y)) >= 2, dy = gradient(Y,s); end
    lv = hypot(dx,dy).*ones(size(tAll));

    % Stores the combined data
    nanCol = NaN(size(tAll));
    kAddRows(app,subj,trial,pt,"position",tAll,nanCol,nanCol,X,Y,lv);
end

       
        %% Section 14
        % Merges position data, clears data, saves CSV files, and updates selected data


        % Clears all Kinovea data
        function kClear(app)
            app.T(:,:) = [];
            kRefresh(app);
        end

        % Saves selected Kinovea data as a CSV
        function kSaveCSV(app)
            [f,p] = uiputfile('data_export.csv');
            figure(app.UIFigure);
            % Stops if the user cancels
            if isequal(f,0), return, end
            % Writes selected data to the CSV
            writetable(app.T(kMask(app),:),fullfile(p,f));
        end

        % Finds rows selected in the subject, trial, and point trees
        function m = kMask(app)
            m = ismember(app.T.Subject,string(treeGetSel(app,app.KSubjectTree))) & ...
                ismember(string(app.T.Trial),string(treeGetSel(app,app.KTrialTree))) & ...
                ismember(app.T.Point,string(treeGetSel(app,app.KPointTree)));
        end

        %% Section 15
        % Refreshes the Kinovea display and plots the selected data

        function kRefresh(app)
            % Updates the subject, trial, and point trees
            treeSync(app,app.KSubjectTree,cellstr(unique(app.T.Subject))');
            treeSync(app,app.KTrialTree,cellstr(string(sort(unique(app.T.Trial))))');
            treeSync(app,app.KPointTree,cellstr(unique(app.T.Point))');
            % Shows only the selected rows in the table
            Tf = app.T(kMask(app),:);
            app.KTable.Data = Tf;
            app.KTable.ColumnName = Tf.Properties.VariableNames;
            % Redraws the graph
            kDraw(app,Tf);
        end

        function kDraw(app,Tf)
            % Clears the current graph
            ax = app.KAxes;
            cla(ax); hold(ax,'on'); legend(ax,'off');
            % Lets both axes rescale to fit newly imported or selected data
            axis(ax,'auto');

            % Stops if no data is selected
            if isempty(Tf)
                if isempty(app.T)
                    title(ax,'Open a folder to begin');
                else
                    title(ax,'No data for this selection');
                end
                hold(ax,'off'); return
            end

            % Chooses what variable to plot
            switch app.KSignalDropDown.Value
                case 'Knee angle (deg)', col = 'Angle'; lab = 'Knee angle (deg)';
                case 'Angular velocity (deg/s)', col = 'AngVel'; lab = 'Angular velocity (deg/s)';
                case 'Horizontal position (units)', col = 'X'; lab = 'Horizontal position (units)';
                case 'Vertical position (units)', col = 'Y'; lab = 'Vertical position (units)';
                otherwise, col = 'LinVel'; lab = 'Linear velocity (units/s)';
            end

            % Stops if the selected variable has no data
            Tf = Tf(~isnan(Tf.(col)),:);
            if isempty(Tf)
                title(ax,'No data for this selection - upload a matching file!');
                hold(ax,'off'); return
            end

            % Chooses gait cycle % or time for the x-axis
            useGait = startsWith(app.KXAxisDropDown.Value,'Gait');
            if useGait
                xl = 'Gait cycle (%)   0 = heel strike, 100 = next heel strike of same foot';
            else
                xl = 'Time (ms)';
            end
            note = '';

            % Chooses the graph type
            switch app.KPlotTypeDropDown.Value
                case 'Line'
                    note = kPlotTrials(app,Tf,col,useGait,@(x,y,c,n) plot(ax,x,y,'Color',c,...
                        'LineWidth',1.5,'DisplayName',n));
                    xlabel(ax,xl); ylabel(ax,lab);
                case 'Scatter'
                    note = kPlotTrials(app,Tf,col,useGait,@(x,y,c,n) scatter(ax,x,y,30,c,'filled','DisplayName',n));
                    xlabel(ax,xl); ylabel(ax,lab);
                case 'Bar (mean by subject)'
                    G = groupsummary(Tf,'Subject','mean',col);
                    bar(ax,categorical(G.Subject),G.("mean_"+col));
                    xlabel(ax,'Subject'); ylabel(ax,['Mean ' lab]);
                case 'Histogram'
                    histogram(ax,Tf.(col));
                    xlabel(ax,lab); ylabel(ax,'Count');
            end

            % Adds graph labels and formatting
            ttl = sprintf('%s | %d points',app.KPlotTypeDropDown.Value,height(Tf));
            if ~isempty(note), ttl = {ttl,note}; end
            title(ax,ttl,'Interpreter','none');
            if useGait && any(strcmp(app.KPlotTypeDropDown.Value,{'Line','Scatter'}))
                xlim(ax,[0 100]);
            else
                xlim(ax,'auto');
            end
            grid(ax,'on'); hold(ax,'off');
        end

        %% Section 16
        % Finds heel strikes using knee angle peaks
        function hsT = kHS(app,subj,trial)
            % Starts with no heel strikes
            hsT = [];
            % Gets angle data for the selected subject and trial
            r = app.T(app.T.Subject == subj & app.T.Trial == trial & app.T.Kind == "angle",:);
            % Stops if no angle data exists
            if isempty(r), return, end
            % Uses the first tracked point
            pts = unique(r.Point);
            r = sortrows(r(r.Point == pts(1),:),'Time_ms');
            % Gets time and knee angle
            t = r.Time_ms; a = abs(r.Angle);
            % Stops if there is not enough data
            if numel(a) < 5, return, end
            % Finds the angle range
            rng = max(a) - min(a);
            if rng == 0, return, end
            % Finds large knee angle peaks
            pk = find(islocalmax(a,'MinProminence',0.25*rng))';
            % Checks if the first point is also a peak
            near = @(i) (a(i) - min(a))/rng >= 0.85;
            if a(1) >= a(2) && near(1), pk = [1 pk]; end
            % Checks if the last point is also a peak
            if a(end) >= a(end-1) && near(numel(a)), pk = [pk numel(a)]; end
            % Keeps separated peaks
            keep = [];
            for i = pk
                if ~isempty(keep) && t(i) - t(keep(end)) < 400
                    % Keeps the larger nearby peak
                    if a(i) > a(keep(end)), keep(end) = i; end
                else
                    keep(end+1) = i; %#ok<AGROW>
                end
            end
            % Returns the first two heel-strike times
            if numel(keep) >= 2, hsT = t(keep(1:2))'; end
        end

        %% Section 17
        % Plots each trial and can normalize gait cycles to 0-100%

        function note = kPlotTrials(app,Tf,col,useGait,fn)
            % Gets all unique subject/trial/point combinations
            ax = app.KAxes; note = "";
            combos = unique(Tf(:,{'Subject','Trial','Point'}),'rows');

            % Creates colors for each trial
            n = height(combos);
            if n <= 7, cmap = lines(n); else, cmap = hsv(n); end

            % Stores mean gait curves
            Ymean = NaN(101,n); missing = strings(0,1);

            % Goes through each trial
            for k = 1:n
                r = Tf(Tf.Subject == combos.Subject(k) & Tf.Trial == combos.Trial(k) & ...
                    Tf.Point == combos.Point(k),:);

                % Sorts data by time
                r = sortrows(r,'Time_ms');
                x = r.Time_ms;
                y = r.(col);

                % Normalizes gait cycle if selected
                if useGait
                    hsT = kHS(app,combos.Subject(k),combos.Trial(k));

                    % Skips trial if two heel strikes are not found
                    if isempty(hsT)
                        missing(end+1) = sprintf('%s trial %g',combos.Subject(k),combos.Trial(k));
                        continue
                    end

                    % Keeps data between the two heel strikes
                    in = x >= hsT(1) & x <= hsT(2);
                    x = (x(in)-hsT(1)) / (hsT(2)-hsT(1)) * 100;
                    y = y(in);

                    % Interpolates data to 0-100%
                    if numel(x) >= 2
                        Ymean(:,k) = interp1(x,y,(0:100)','linear');
                    end
                end

                % Plots the trial
                fn(x,y,cmap(k,:),sprintf('%s trial %g: %s',combos.Subject(k),combos.Trial(k),combos.Point(k)));
            end

            % Plots the mean gait curve
            if useGait && app.KMeanCheckBox.Value && sum(any(~isnan(Ymean),1)) > 1
                plot(ax,0:100,mean(Ymean,2,'omitnan'),'k-','LineWidth',3,'DisplayName','Mean');
            end

            % Shows which trials could not be normalized
            if ~isempty(missing)
                note = ['No full gait cycle (needs a knee angle with 2 heel strikes): ' ...
                    char(strjoin(unique(missing),', '))];
            end

            % Shows the legend
            legend(ax,'Location','best','Interpreter','none');
        end

        %% Section 18
        % Loads OpenCap/OpenSim motion files and marker data

        % Reads an OpenSim .mot file
        function [names,data] = oReadMot(~,file)
            % Reads all lines from the file
            txt = readlines(file);
            % Finds where the header ends
            h = find(contains(txt,'endheader'),1);
            % Gets the column names
            names = cellstr(split(strtrim(txt(h+1)),sprintf('\t')));
            names = names(~cellfun(@isempty,names))';
            % Reads the numeric data
            data = readmatrix(file,'FileType','text','Delimiter','\t','NumHeaderLines',h+1);
            % Keeps only the needed columns
            data = data(:,1:numel(names));
            % Removes empty rows
            data = data(all(~isnan(data),2),:);
        end

        % Reads an OpenCap/OpenSim .trc marker file
        function [t,names,D,scale] = oReadTrc(~,file)
            % Reads the file text
            txt = readlines(file);
            % Reads marker information
            info = split(txt(3),sprintf('\t'));
            % Converts mm to meters when needed
            scale = 1;
            if numel(info) >= 5 && strcmpi(strtrim(info(5)),'mm'), scale = 1/1000; end
            % Reads marker names
            hdr = strtrim(split(txt(4),sprintf('\t')));
            names = cellstr(hdr(3:end));
            names = names(~cellfun(@isempty,names))';
            % Reads the numeric marker data
            D = readmatrix(file,'FileType','text','Delimiter','\t','NumHeaderLines',5);
            % Makes sure the correct number of columns exists
            need = 2 + 3*numel(names);
            if size(D,2) < need, D(:,end+1:need) = NaN; end
            D = D(~isnan(D(:,2)),1:need);
            % Gets the time column
            t = D(:,2);
        end

        % Gets X,Y,Z coordinates for one marker
        function P = oMarker(~,names,D,nm,scale)
            % Finds the selected marker
            i = find(strcmp(names,[nm '_study']),1);
            if isempty(i), i = find(strcmp(names,nm),1); end
            % Stops if the marker is not found
            if isempty(i), P = []; return, end
            % Gets the marker coordinates and applies the scale
            P = D(:,2+3*(i-1)+(1:3)) * scale;
        end

        %% Section 19
        % Finds the subject, data source, and matching TRC file for a MOT file

        function [subj,src,trc] = oDescribe(~,fold,nm,root)
            % Looks for the subject number in the file name
            subj = regexp(nm,'SUBJECT\d+','match','once');

            % If not found, looks for the subject in the folder path
            if isempty(subj)
                tok = regexpi(fold,'(?:^|[\\/])(subject[^\\/]*)','tokens');
                if ~isempty(tok), subj = tok{end}{1}; end
            end

            % Uses the folder name if no subject was found
            if isempty(subj)
                rel = regexprep(fold(min(numel(root),numel(fold))+1:end),'^[\\/]+','');
                subj = regexp(rel,'^[^\\/]+','match','once');
                if isempty(subj), [~,subj] = fileparts(root); end
            end

            % Starts with OpenCap as the default source
            src = 'OpenCap';
            trc = '';

            % Checks if the file came from MOCAP data
            base = regexp(fold,'^(.*)[\\/]OpenSimData[\\/]','tokens','once');
            tokV = regexp(fold,'[\\/]Video[\\/]([^\\/]+)[\\/](\d+-cameras)','tokens','once');

            % Uses the matching MOCAP TRC file
            if ~isempty(regexp(fold,'[\\/]Mocap[\\/]','once'))
                src = 'Mocap';
                if ~isempty(base)
                    trc = fullfile(base{1},'MarkerData','Mocap',[nm '.trc']);
                end

                % Uses the matching video TRC file
            elseif ~isempty(tokV)
                src = ['Video ' tokV{1} ' ' tokV{2}];
                if ~isempty(base)
                    trc = fullfile(base{1},'MarkerData','Video',tokV{1},tokV{2},[nm '_videoAndMocap.trc']);
                end
            end

            % If needed, checks for a TRC file beside the MOT file
            if isempty(trc) || ~isfile(trc)
                c = fullfile(fold,[nm '.trc']);
                if isfile(c), trc = c; else, trc = ''; end
            end
        end
       
        %% Section 20
        % Loads walking OpenCap .mot files from a folder and its subfolders

        function oLoadFolder(app,folder,shownAs,quiet)
            % Sets default options
            if nargin < 3, shownAs = folder; end
            if nargin < 4, quiet = false; end

            % Finds all .mot files
            files = dir(fullfile(folder,'**','*.mot'));

            % Removes temporary or Mac system files
            if ~isempty(files)
                files = files(~startsWith({files.name},'._') & ~contains({files.folder},'__MACOSX'));
            end

            % Checks if the folder contains IK/OpenCap data
            if ~isempty(files)
                isIK = ~cellfun(@isempty,regexp({files.folder},'[\\/]IK$','once'));

                % Keeps Mocap and 5-camera files when IK data is found
                if any(isIK)
                    isMocap = ~cellfun(@isempty,regexp({files.folder},'[\\/]Mocap[\\/]','once'));
                    is5cam = contains({files.folder},'5-cameras');
                    files = files(isIK & (isMocap | is5cam));
                else
                    % Otherwise keeps files from Kinematics folders
                    inKin = contains({files.folder},'Kinematics');
                    if any(inKin), files = files(inKin); end
                end
            end

            % Removes non-gait movement files
            nSkipped = 0;
            if ~isempty(files)
                notGait = ~cellfun(@isempty,regexpi({files.name},...
                    'squat|(?<![a-z])sts|sit[_\s-]*to|(?<![a-z])dj|jump|static|neutral|calib|lunge|default|dummy|forces','once'));
                nSkipped = sum(notGait);
                files = files(~notGait);
            end

            % Stops if no usable OpenCap files were found
            if isempty(files)
                if quiet, return, end

                % Gives a different message if only CSV files exist
                if ~isempty(dir(fullfile(folder,'**','*.csv')))
                    msg = ['That folder has .csv files but no OpenCap .mot files. ' ...
                        'Kinovea CSV data goes in the Kinovea (CSV) tab > "Open folder".'];
                else
                    msg = 'No walking OpenCap .mot files found in there.';
                end

                % Shows the error message
                uialert(app.UIFigure,msg,'Load error');
                return
            end

            % Shows a loading window
            if ~quiet
                dlg = uiprogressdlg(app.UIFigure,'Title','Loading OpenCap data',...
                    'Message','Reading .mot and .trc files...');
            end

            %% Section 21
            % Loads each OpenCap trial and updates the app controls

            % Creates storage for loaded trials and errors
            trials = struct('name',{},'subject',{},'trial',{},'source',{},'names',{},'data',{},'ev',{});
            problems = strings(0,1);

            % Goes through every file
            for k = 1:numel(files)
                % Updates the loading bar
                if ~quiet, dlg.Value = k/numel(files); end
                try
                    % Reads the MOT file
                    [names,data] = oReadMot(app,fullfile(files(k).folder,files(k).name));
                    % Gets the file name
                    [~,nm] = fileparts(files(k).name);
                    % Finds subject, source, and matching TRC file
                    [subj,src,trc] = oDescribe(app,files(k).folder,nm,folder);
                    % Gets the trial name
                    trl = strtrim(regexprep(nm,'[_\s-]*SUBJECT\d+[_\s-]*',''));
                    if isempty(trl), trl = nm; end

                    % Finds heel strikes from TRC markers or joint angles
                    ev = [];
                    if ~isempty(trc)
                        try ev = oEventsFromTrc(app,trc,data(:,1)); catch, ev = []; end
                    end
                    if isempty(ev) || (numel(ev.hsR) < 2 && numel(ev.hsL) < 2)
                        ev = oGaitEvents(app,names,data);
                    end

                    % Stores the completed trial
                    trials(end+1) = struct('name',[subj ' - ' trl],'subject',subj,'trial',trl,...
                        'source',src,'names',{names},'data',data,'ev',ev); %#ok<AGROW>
                catch err
                    % Saves any loading errors
                    problems(end+1,1) = string(files(k).name) + ": " + string(err.message); %#ok<AGROW>
                end
            end

            % Closes the loading window
            if ~quiet, close(dlg); end

            % Stops if no trials loaded
            if isempty(trials)
                if ~quiet, uialert(app.UIFigure,strjoin(problems,newline),'Load error'); end
                return
            end

            % Stores all loaded trials
            app.OTrials = trials;

            % Shows how many non-gait files were skipped
            if nSkipped > 0
                shownAs = sprintf('%s (%d non-gait file(s) skipped)',shownAs,nSkipped);
            end
            app.OFolderLabel.Text = shownAs;
            app.OFolderLabel.Tooltip = shownAs;

            % Creates the joint list from all loaded files
            joints = {};
            for k = 1:numel(trials), joints = [joints,trials(k).names(2:end)]; end %#ok<AGROW>
            joints = unique(joints,'stable');
            % Removes beta columns
            joints = joints(~endsWith(joints,'_beta'));
            % Updates the joint dropdown
            app.OJointDropDown.Items = joints;
            if any(strcmp(joints,'knee_angle_r')), app.OJointDropDown.Value = 'knee_angle_r'; end

            % Creates the data source list
            srcs = unique({trials.source});
            % Puts Mocap first
            srcs = [srcs(strcmp(srcs,'Mocap')),srcs(~strcmp(srcs,'Mocap'))];
            % Adds All sources when multiple sources exist
            if numel(srcs) > 1, srcs{end+1} = 'All sources'; end
            app.OSourceDropDown.Items = srcs;
            app.OSourceDropDown.Value = srcs{1};

            % Updates subject and trial selection trees
            subjItems = unique({trials.subject});
            trialItems = unique({trials.trial});
            treePopulate(app,app.OSubjectTree,subjItems,subjItems);
            treePopulate(app,app.OTrialTree,trialItems,trialItems);

            % Refreshes the OpenCap display
            oUpdate(app);

            % Warns if some files failed to load
            if ~isempty(problems) && ~quiet
                uialert(app.UIFigure,strjoin(problems,newline),'Some files could not be loaded');
            end
        end

            %% Section 22
            % Lets the user load OpenCap data from a folder or ZIP files

            function oFolderPushed(app)
                % Starts in Downloads
                start = fullfile(app.Home_Directory,'Downloads');
                if ~isfolder(start), start = pwd; end

                % Lets the user choose a folder
                folder = uigetdir(start,'Select a subject folder (or the folder holding subject2, subject3, ...)');
                figure(app.UIFigure);

                % Stops if canceled
                if isequal(folder,0), return, end

                % Loads the selected folder
                oLoadFolder(app,folder);
            end

            % Opens and loads OpenCap ZIP files
            function oZipPushed(app)
                % Starts in Downloads
                start = fullfile(app.Home_Directory,'Downloads');
                if ~isfolder(start), start = pwd; end

                % Lets the user choose ZIP files
                [f,p] = uigetfile('*.zip','Select OpenCap zip file(s)','MultiSelect','on');
                figure(app.UIFigure);

                % Stops if canceled
                if isequal(f,0), return, end
                f = cellstr(f);

                % Creates a temporary folder
                tmpRoot = fullfile(tempdir,'GaitApp_OpenCap');
                if isfolder(tmpRoot), rmdir(tmpRoot,'s'); end

                % Stores unzip errors
                problems = strings(0,1);

                % Unzips each file
                for k = 1:numel(f)
                    [~,zipBase] = fileparts(f{k});
                    try
                        unzip(fullfile(p,f{k}),fullfile(tmpRoot,zipBase));
                    catch err
                        problems(end+1,1) = string(f{k}) + ": " + string(err.message);
                    end
                end

                % Shows unzip errors
                if ~isempty(problems)
                    uialert(app.UIFigure,strjoin(problems,newline),'Could not unzip');
                end

                % Loads the unzipped data
                if isfolder(tmpRoot)
                    oLoadFolder(app,tmpRoot,strjoin(f,', '));
                end
            end

            %% Section 23
            % Finds heel-strike and toe-off events from OpenCap marker data

            % Finds gait events from TRC marker data
            function ev = oEventsFromTrc(app,file,tm)
                ev = [];

                % Reads marker positions
                [t,names,D,scale] = oReadTrc(app,file);
                g = @(nm) oMarker(app,names,D,nm,scale);

                % Gets pelvis markers
                rA = g('r.ASIS'); lA = g('l.ASIS');
                rP = g('r.PSIS'); lP = g('l.PSIS');

                % Stops if required markers are missing
                if any(cellfun(@isempty,{rA,lA,rP,lP})), return, end

                % Finds the forward walking direction
                fwd = (rA + lA)/2 - (rP + lP)/2;
                fwd(:,2) = 0;
                fwd = fwd ./ vecnorm(fwd,2,2);

                % Creates storage for gait events
                ev = struct('hsR',[],'hsL',[],'toR',[],'toL',[],'method','markers (.trc)');
                sides = {'r','l'};

                % Checks right and left sides
                for s = 1:2
                    % Gets heel, toe, and pelvis markers
                    calc = g([sides{s} '_calc']);
                    toe = g([sides{s} '_toe']);
                    psis = g([sides{s} '.PSIS']);

                    % Stops if markers are missing
                    if isempty(calc) || isempty(toe), ev = []; return, end

                    % Calculates heel and toe positions
                    heel = sum(fwd .* (calc - psis),2);
                    toeX = sum(fwd .* (toe - psis),2);

                    % Finds heel-strike and toe-off frames
                    [hs,to] = oEventsFromSignals(app,heel,toeX,t);

                    % Converts TRC times to MOT row numbers
                    hs = oToMotIdx(app,t(hs),tm);
                    to = oToMotIdx(app,t(to),tm);

                    % Saves right or left events
                    if s == 1
                        ev.hsR = hs; ev.toR = to;
                    else
                        ev.hsL = hs; ev.toL = to;
                    end
                end
            end

            %% Section 24
            % Converts event times to MOT row numbers
            function idx = oToMotIdx(~,te,tm)
                % Stops if no event times exist
                if isempty(te), idx = []; return, end
                % Finds the closest matching MOT row
                idx = reshape(round(interp1(tm,1:numel(tm),te,'nearest','extrap')),1,[]);
                % Keeps indexes in the valid range
                idx = min(max(idx,1),numel(tm));
            end

            % Finds heel-strike and toe-off frames
            function [hs,to] = oEventsFromSignals(app,heel,toe,t)
                % Finds heel strikes from heel-position peaks
                hs = oFindHS(app,heel,t);

                % Creates space for toe-off events
                to = zeros(1,max(numel(hs)-1,0));

                % Finds the lowest toe position between heel strikes
                for c = 1:numel(hs)-1
                    [~,i] = min(toe(hs(c):hs(c+1)));
                    to(c) = hs(c) + i - 1;
                end
            end

            % Finds heel strikes from major heel-position peaks
            function hs = oFindHS(~,heel,t)
                % Finds the heel signal range
                rng = max(heel) - min(heel);

                % Stops if the signal is too small
                if ~(rng > 0) || numel(heel) < 3, hs = []; return, end

                % Finds strong local peaks
                hs = find(islocalmax(heel,'MinProminence',0.3*rng))';

                % Checks if the first or last frame is also a peak
                near = @(i) (heel(i)-min(heel))/rng >= 0.8;
                if heel(1) >= heel(2) && near(1), hs = [1 hs]; end
                if heel(end) >= heel(end-1) && near(numel(heel)), hs = [hs numel(heel)]; end

                % Removes peaks that are too close together
                keep = [];
                for i = hs
                    if ~isempty(keep) && (t(i)-t(keep(end))) < 0.4
                        % Keeps the larger nearby peak
                        if heel(i) > heel(keep(end)), keep(end) = i; end
                    else
                        keep(end+1) = i;
                    end
                end

                % Returns the filtered heel-strike frames
                hs = keep;
            end

        %% Section 25
        % Estimates gait events from joint angles and finds full gait cycles

        % Uses joint angles when no TRC marker file is available
            function ev = oGaitEvents(app,names,data)
                % Creates empty gait-event storage
                ev = struct('hsR',[],'hsL',[],'toR',[],'toL',[],'method','joint angles (estimate)');

                % Required joint-angle columns
                need = {'pelvis_tilt','hip_flexion_r','knee_angle_r','ankle_angle_r', ...
                    'hip_flexion_l','knee_angle_l','ankle_angle_l'};

                % Stops if required columns are missing
                if ~all(ismember(need,names)), return, end

                % Gets time and joint-angle data
                t = data(:,1);
                getc = @(nm) data(:,find(strcmp(names,nm),1));

                % Checks right and left legs
                sides = {'r','l'};
                for s = 1:2
                    sd = sides{s};

                    % Estimates thigh and shank motion
                    thigh = deg2rad(getc(['pelvis_tilt']) + getc(['hip_flexion_' sd]));
                    shank = thigh - deg2rad(getc(['knee_angle_' sd]));

                    % Estimates heel and toe position
                    heel = 0.42*sin(thigh) + 0.43*sin(shank);
                    toe = heel + 0.18*cos(shank + deg2rad(getc(['ankle_angle_' sd])));

                    % Finds heel-strike and toe-off events
                    [hs,to] = oEventsFromSignals(app,heel,toe,t);

                    % Saves right or left events
                    if s == 1
                        ev.hsR = hs; ev.toR = to;
                    else
                        ev.hsL = hs; ev.toL = to;
                    end
                end
            end

            % Finds one full gait cycle for a selected joint
            function [a,b,to,lab] = oPickCycle(~,ev,joint)
                % Starts with no selected cycle
                a = []; b = []; to = []; lab = '';

                % Chooses right or left side based on the joint name
                if endsWith(joint,'_l'), order = 'lr'; else, order = 'rl'; end

                % Tries the preferred leg first
                for o = order
                    if o == 'r'
                        hs = ev.hsR; tt = ev.toR;
                    else
                        hs = ev.hsL; tt = ev.toL;
                    end

                    % Uses two heel strikes to define a full gait cycle
                    if numel(hs) >= 2
                        a = hs(1);
                        b = hs(2);
                        to = tt(1);
                        lab = upper(o) + " HS to " + upper(o) + " HS";
                        return
                    end
                end
            end

       %% Section 26
% Selects OpenCap trials, updates plots/tables, and exports results

function sel = oSelected(app)
    % Starts with no selected trials
    sel = [];
    if isempty(app.OTrials), return, end

    % Finds selected subjects and trials
    m = ismember({app.OTrials.subject},treeGetSel(app,app.OSubjectTree)) & ...
        ismember({app.OTrials.trial},treeGetSel(app,app.OTrialTree));

    % Filters by data source
    src = app.OSourceDropDown.Value;
    if ~strcmp(src,'All sources'), m = m & strcmp({app.OTrials.source},src); end

    % Returns selected trial indexes
    sel = find(m);
end

function oUpdate(app)
    % Clears the current OpenCap plot
    ax = app.OAxes;
    cla(ax); legend(ax,'off');

    % Stops if no trials are loaded
    if isempty(app.OTrials)
        title(ax,'Open a subject folder (or zip) to begin');
        app.OTable.Data = table();
        return
    end

    % Gets selected trials
    sel = oSelected(app);
    if isempty(sel)
        title(ax,'Select at least one subject and trial');
        app.OTable.Data = table();
        return
    end

    % Gets current plot settings
    joint = app.OJointDropDown.Value;
    normMode = app.OXAxisDropDown.Value;
    useGait = startsWith(normMode,'Gait');
    useNorm = ~strcmp(normMode,'Time (s)');
    allSrc = strcmp(app.OSourceDropDown.Value,'All sources');
    evt = app.OEventDropDown.Value;

    % Prepares colors and result storage
    cmap = lines(numel(sel));
    rows = cell(0,12);
    Y = NaN(101,numel(sel));
    skipped = {};
    hold(ax,'on');

    % Goes through each selected trial
    for k = 1:numel(sel)
        tr = app.OTrials(sel(k));

        % Finds the selected joint column
        col = find(strcmp(tr.names,joint),1);
        if isempty(col), continue, end

        % Gets joint and time data
        y = tr.data(:,col);
        t = tr.data(:,1);

        % % Applies selected smoothing
        % switch app.OSmoothDropDown.Value
        %     case 'Moving average'
        %         y = smoothdata(y,'movmean');
        %     case 'Savitzky-Golay'
        %         y = smoothdata(y,'sgolay');
        % end

       

        % Creates the trial label
        nm = tr.name;
        if allSrc, nm = [nm ' [' tr.source ']']; end

        % Starts gait-cycle values
        cyc = "";
        cycT = NaN;
        toPct = NaN;

        % Normalizes using a gait cycle
        if useGait
            [a,b,to,cyc] = oPickCycle(app,tr.ev,joint);

            % Skips trials without a full gait cycle
            if isempty(a)
                skipped{end+1} = nm;
                continue
            end

            % Keeps one full gait cycle
            y = y(a:b);
            x = linspace(0,100,numel(y))';

            % Interpolates to 0-100%
            Y(:,k) = interp1(x,y,(0:100)','linear');

            % Calculates cycle time and toe-off percent
            cycT = t(b)-t(a);
            toPct = 100*(to-a)/(b-a);

            % Draws toe-off line if selected
            if app.OToeOffCheckBox.Value
                xline(ax,toPct,'--','Color',cmap(k,:),'LineWidth',1,'HandleVisibility','off');
            end

        % Normalizes the whole trial
        elseif useNorm
            x = linspace(0,100,numel(y))';
            Y(:,k) = interp1(x,y,(0:100)','linear');

        % Uses regular time
        else
            x = t-t(1);
        end

        % Plots the trial
        plot(ax,x,y,'Color',cmap(k,:),'LineWidth',1.5,'DisplayName',nm);

        % Finds maximum and minimum values
        [pk,ip] = max(y);
        [tv,it] = min(y);

        % Marks the maximum
        if any(strcmp(evt,{'Peak (max)','Both'}))
            plot(ax,x(ip),pk,'o','MarkerFaceColor',cmap(k,:),...
                'MarkerEdgeColor','k','MarkerSize',8,'HandleVisibility','off');
        end

        % Marks the minimum
        if any(strcmp(evt,{'Trough (min)','Both'}))
            plot(ax,x(it),tv,'s','MarkerFaceColor',cmap(k,:),...
                'MarkerEdgeColor','k','MarkerSize',8,'HandleVisibility','off');
        end

        % Adds trial results to the table
        rows(end+1,:) = {tr.name,tr.subject,tr.source,char(cyc),tr.ev.method,...
            round(cycT,3),round(toPct,1),round(pk,2),round(x(ip),2),...
            round(tv,2),round(x(it),2),round(pk-tv,2)};
    end

    % Plots the mean curve
    if useNorm && app.OMeanCheckBox.Value && size(rows,1) > 1
        plot(ax,0:100,mean(Y,2,'omitnan'),'k-','LineWidth',3,'DisplayName','Mean');
    end

    % Finishes the graph
    hold(ax,'off');
    grid(ax,'on');

    % Sets the x-axis label
    if useGait
        xl = 'Gait cycle (%)   0 = heel strike, 100 = next heel strike of same foot';
        xu = 'pct';
    elseif useNorm
        xl = 'Percent of trial (%)';
        xu = 'pct';
    else
        xl = 'Time (s)';
        xu = 's';
    end

    % Sets the y-axis label
    if startsWith(joint,'pelvis_t')
        yl = [strrep(joint,'_',' ') ' (m)'];
    else
        yl = [strrep(joint,'_',' ') ' (deg)'];
    end

    % Creates the graph title
    ttl = strrep(joint,'_',' ');
    if useGait && app.OToeOffCheckBox.Value
        ttl = [ttl '   (dashed line = toe-off)'];
    end

    % Lists trials without a full gait cycle
    if ~isempty(skipped)
        ttl = {ttl,['No full gait cycle found in: ' strjoin(skipped,', ')]};
    end

    % Applies labels and formatting
    xlabel(ax,xl);
    ylabel(ax,yl);
    title(ax,ttl,'Interpreter','none');
    if useNorm, xlim(ax,[0 100]); else, xlim(ax,'auto'); end
    legend(ax,'Interpreter','none','Location','best');

    % Updates the summary table
    app.OTable.Data = cell2table(rows,'VariableNames',...
        {'Trial','Subject','Source','Cycle','Events_from','CycleTime_s','ToeOff_pct',...
        'Max',['Max_at_' xu],'Min',['Min_at_' xu],'ROM'});
    app.OTable.ColumnName = app.OTable.Data.Properties.VariableNames;
end

% Saves the current OpenCap plot
function oExportPlot(app)
    [f,p] = uiputfile({'*.png';'*.pdf'},'Save plot','kinematics_plot.png');
    figure(app.UIFigure);
    if isequal(f,0), return, end
    exportgraphics(app.OAxes,fullfile(p,f),'Resolution',200);
end

% Saves the summary table as a CSV
            function oExportTable(app)
                if isempty(app.OTable.Data), return, end
                [f,p] = uiputfile('*.csv','Save summary table','kinematics_summary.csv');
                figure(app.UIFigure);
                if isequal(f,0), return, end
                writetable(app.OTable.Data,fullfile(p,f));
            end
    end

    % Callbacks that handle component events
    methods (Access = private)

        % Code that executes after component creation
        function startupFcn(app)
            setupApp(app);
        end
    end

    % Component initialization
    methods (Access = private)

        % Create UIFigure and components
        function createComponents(app)

            % Create UIFigure and hide until all components are created
            app.UIFigure = uifigure('Visible', 'off');
            app.UIFigure.Position = [100 100 1150 740];
            app.UIFigure.Name = 'MATLAB App';

            % Create TabGroup
            app.TabGroup = uitabgroup(app.UIFigure);
            app.TabGroup.Position = [1 1 1150 740];

            % Create Tab
            app.Tab = uitab(app.TabGroup);
            app.Tab.Title = 'Tab';

            % Create UIAxes3
            app.UIAxes3 = uiaxes(app.Tab);
            title(app.UIAxes3, 'Title')
            xlabel(app.UIAxes3, 'X')
            ylabel(app.UIAxes3, 'Y')
            zlabel(app.UIAxes3, 'Z')
            app.UIAxes3.Position = [324 250 816 454];

            % Create Label
            app.Label = uilabel(app.Tab);
            app.Label.Position = [15 676 34 22];

            % Create Label2
            app.Label2 = uilabel(app.Tab);
            app.Label2.Position = [21 650 280 20];
            app.Label2.Text = 'Label2';

            % Create Tree3
            app.Tree3 = uitree(app.Tab, 'checkbox');
            app.Tree3.Position = [21 300 280 110];

            % Create Node_3
            app.Node_3 = uitreenode(app.Tree3);
            app.Node_3.Text = 'Node';

            % Create Node2_3
            app.Node2_3 = uitreenode(app.Node_3);
            app.Node2_3.Text = 'Node2';

            % Create Node3_3
            app.Node3_3 = uitreenode(app.Node_3);
            app.Node3_3.Text = 'Node3';

            % Create Node4_3
            app.Node4_3 = uitreenode(app.Node_3);
            app.Node4_3.Text = 'Node4';

            % Create Label3
            app.Label3 = uilabel(app.Tab);
            app.Label3.Position = [21 532 280 20];
            app.Label3.Text = 'Label3';

            % Create Label4
            app.Label4 = uilabel(app.Tab);
            app.Label4.Position = [21 414 280 20];
            app.Label4.Text = 'Label4';

            % Create Tree
            app.Tree = uitree(app.Tab, 'checkbox');
            app.Tree.Position = [21 557 280 91];

            % Create Node
            app.Node = uitreenode(app.Tree);
            app.Node.Text = 'Node';

            % Create Node2
            app.Node2 = uitreenode(app.Node);
            app.Node2.Text = 'Node2';

            % Create Node3
            app.Node3 = uitreenode(app.Node);
            app.Node3.Text = 'Node3';

            % Create Node4
            app.Node4 = uitreenode(app.Node);
            app.Node4.Text = 'Node4';

            % Create Tree2
            app.Tree2 = uitree(app.Tab, 'checkbox');
            app.Tree2.Position = [21 438 280 90];

            % Create Node_2
            app.Node_2 = uitreenode(app.Tree2);
            app.Node_2.Text = 'Node';

            % Create Node2_2
            app.Node2_2 = uitreenode(app.Node_2);
            app.Node2_2.Text = 'Node2';

            % Create Node3_2
            app.Node3_2 = uitreenode(app.Node_2);
            app.Node3_2.Text = 'Node3';

            % Create Node4_2
            app.Node4_2 = uitreenode(app.Node_2);
            app.Node4_2.Text = 'Node4';

            % Create Button
            app.Button = uibutton(app.Tab, 'push');
            app.Button.Position = [21 84 280 23];

            % Create Button2
            app.Button2 = uibutton(app.Tab, 'push');
            app.Button2.Position = [21 44 280 30];
            app.Button2.Text = 'Button2';

            % Create Button3
            app.Button3 = uibutton(app.Tab, 'push');
            app.Button3.Position = [21 10 280 30];
            app.Button3.Text = 'Button3';

            % Create UITable
            app.UITable = uitable(app.Tab);
            app.UITable.ColumnName = {'Column 1'; 'Column 2'; 'Column 3'; 'Column 4'};
            app.UITable.RowName = {};
            app.UITable.Position = [324 10 816 225];

            % Create DropDownLabel
            app.DropDownLabel = uilabel(app.Tab);
            app.DropDownLabel.HorizontalAlignment = 'right';
            app.DropDownLabel.Position = [18 250 66 22];
            app.DropDownLabel.Text = 'Drop Down';

            % Create DropDown
            app.DropDown = uidropdown(app.Tab);
            app.DropDown.Position = [99 250 202 22];

            % Create DropDown2Label
            app.DropDown2Label = uilabel(app.Tab);
            app.DropDown2Label.HorizontalAlignment = 'right';
            app.DropDown2Label.Position = [12 190 72 22];
            app.DropDown2Label.Text = 'Drop Down2';

            % Create DropDown2
            app.DropDown2 = uidropdown(app.Tab);
            app.DropDown2.Position = [99 190 202 22];

            % Create DropDown3Label
            app.DropDown3Label = uilabel(app.Tab);
            app.DropDown3Label.HorizontalAlignment = 'right';
            app.DropDown3Label.Position = [18 140 72 22];
            app.DropDown3Label.Text = 'Drop Down3';

            % Create DropDown3
            app.DropDown3 = uidropdown(app.Tab);
            app.DropDown3.Position = [101 140 200 22];

            % Create CheckBox
            app.CheckBox = uicheckbox(app.Tab);
            app.CheckBox.Position = [24 119 81 22];

            % Create Tab2
            app.Tab2 = uitab(app.TabGroup);
            app.Tab2.Title = 'Tab2';

            % Create UIAxes2
            app.UIAxes2 = uiaxes(app.Tab2);
            title(app.UIAxes2, 'Title')
            xlabel(app.UIAxes2, 'X')
            ylabel(app.UIAxes2, 'Y')
            zlabel(app.UIAxes2, 'Z')
            app.UIAxes2.Position = [300 279 840 425];

            % Create Label5
            app.Label5 = uilabel(app.Tab2);
            app.Label5.Position = [21 640 250 22];
            app.Label5.Text = 'Label5';

            % Create Label6
            app.Label6 = uilabel(app.Tab2);
            app.Label6.Position = [21 562 250 20];
            app.Label6.Text = 'Label6';

            % Create Label7
            app.Label7 = uilabel(app.Tab2);
            app.Label7.Position = [21 472 250 20];
            app.Label7.Text = 'Label7';

            % Create Button4
            app.Button4 = uibutton(app.Tab2, 'push');
            app.Button4.Position = [21 666 123 30];
            app.Button4.Text = 'Button4';

            % Create Button5
            app.Button5 = uibutton(app.Tab2, 'push');
            app.Button5.Position = [148 666 123 30];
            app.Button5.Text = 'Button5';

            % Create Button6
            app.Button6 = uibutton(app.Tab2, 'push');
            app.Button6.Position = [21 55 250 30];
            app.Button6.Text = 'Button6';

            % Create Button7
            app.Button7 = uibutton(app.Tab2, 'push');
            app.Button7.Position = [21 21 250 30];
            app.Button7.Text = 'Button7';

            % Create CheckBox3
            app.CheckBox3 = uicheckbox(app.Tab2);
            app.CheckBox3.Text = 'Check Box3';
            app.CheckBox3.Position = [21 143 250 22];

            % Create UITable2
            app.UITable2 = uitable(app.Tab2);
            app.UITable2.ColumnName = {'Column 1'; 'Column 2'; 'Column 3'; 'Column 4'};
            app.UITable2.RowName = {};
            app.UITable2.Position = [291 10 849 259];

            % Create CheckBox2
            app.CheckBox2 = uicheckbox(app.Tab2);
            app.CheckBox2.Text = 'Check Box2';
            app.CheckBox2.Position = [21 169 250 22];

            % Create DropDown4Label
            app.DropDown4Label = uilabel(app.Tab2);
            app.DropDown4Label.HorizontalAlignment = 'right';
            app.DropDown4Label.Position = [32 600 72 22];
            app.DropDown4Label.Text = 'Drop Down4';

            % Create DropDown4
            app.DropDown4 = uidropdown(app.Tab2);
            app.DropDown4.Position = [119 600 100 22];

            % Create DropDown5Label
            app.DropDown5Label = uilabel(app.Tab2);
            app.DropDown5Label.HorizontalAlignment = 'right';
            app.DropDown5Label.Position = [24 316 72 22];
            app.DropDown5Label.Text = 'Drop Down5';

            % Create DropDown5
            app.DropDown5 = uidropdown(app.Tab2);
            app.DropDown5.Position = [111 316 100 22];

            % Create DropDown6Label
            app.DropDown6Label = uilabel(app.Tab2);
            app.DropDown6Label.HorizontalAlignment = 'right';
            app.DropDown6Label.Position = [24 279 72 22];
            app.DropDown6Label.Text = 'Drop Down6';

            % Create DropDown6
            app.DropDown6 = uidropdown(app.Tab2);
            app.DropDown6.Position = [111 279 100 22];

            % Create Tree5
            app.Tree5 = uitree(app.Tab2, 'checkbox');
            app.Tree5.Position = [21 387 250 81];

            % Create Node_5
            app.Node_5 = uitreenode(app.Tree5);
            app.Node_5.Text = 'Node';

            % Create Node2_5
            app.Node2_5 = uitreenode(app.Node_5);
            app.Node2_5.Text = 'Node2';

            % Create Node3_5
            app.Node3_5 = uitreenode(app.Node_5);
            app.Node3_5.Text = 'Node3';

            % Create Node4_5
            app.Node4_5 = uitreenode(app.Node_5);
            app.Node4_5.Text = 'Node4';

            % Create Tree4
            app.Tree4 = uitree(app.Tab2, 'checkbox');
            app.Tree4.Position = [21 496 250 62];

            % Create Node_4
            app.Node_4 = uitreenode(app.Tree4);
            app.Node_4.Text = 'Node';

            % Create Node2_4
            app.Node2_4 = uitreenode(app.Node_4);
            app.Node2_4.Text = 'Node2';

            % Create Node3_4
            app.Node3_4 = uitreenode(app.Node_4);
            app.Node3_4.Text = 'Node3';

            % Create Node4_4
            app.Node4_4 = uitreenode(app.Node_4);
            app.Node4_4.Text = 'Node4';

            % Create DropDown7Label
            app.DropDown7Label = uilabel(app.Tab2);
            app.DropDown7Label.HorizontalAlignment = 'right';
            app.DropDown7Label.Position = [24 213 72 22];
            app.DropDown7Label.Text = 'Drop Down7';

            % Create DropDown7
            app.DropDown7 = uidropdown(app.Tab2);
            app.DropDown7.Position = [111 211 100 22];

            % Create DropDown8Label
            app.DropDown8Label = uilabel(app.Tab2);
            app.DropDown8Label.HorizontalAlignment = 'right';
            app.DropDown8Label.Position = [24 98 72 22];
            app.DropDown8Label.Text = 'Drop Down8';

            % Create DropDown8
            app.DropDown8 = uidropdown(app.Tab2);
            app.DropDown8.Position = [111 98 100 22];

            % Show the figure after all components are created
            app.UIFigure.Visible = 'on';
        end
    end

    % App creation and deletion
    methods (Access = public)

        % Construct app
        function app = Final_Gait_Lab_App_1

            % Create UIFigure and components
            createComponents(app)

            % Register the app with App Designer
            registerApp(app, app.UIFigure)

            % Execute the startup function
            runStartupFcn(app, @startupFcn)

            if nargout == 0
                clear app
            end
        end

        % Code that executes before app deletion
        function delete(app)

            % Delete UIFigure when app is deleted
            delete(app.UIFigure)
        end
    end
end