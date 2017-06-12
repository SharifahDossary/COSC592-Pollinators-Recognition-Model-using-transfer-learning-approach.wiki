`function varargout = PRModelGUI(varargin)`
> % PRMODELGUI MATLAB code for PRModelGUI.fig
> %      PRMODELGUI, by itself, creates a new PRMODELGUI or raises the existing
> %      singleton*.
> %
> %      H = PRMODELGUI returns the handle to a new PRMODELGUI or the handle to
> %      the existing singleton*.
> %
> %      PRMODELGUI('CALLBACK',hObject,eventData,handles,...) calls the local
> %      function named CALLBACK in PRMODELGUI.M with the given input arguments.
> %
> %      PRMODELGUI('Property','Value',...) creates a new PRMODELGUI or raises the
> %      existing singleton*.  Starting from the left, property value pairs are
> %      applied to the GUI before PRModelGUI_OpeningFcn gets called.  An
> %      unrecognized property name or invalid value makes property application
> %      stop.  All inputs are passed to PRModelGUI_OpeningFcn via varargin.
> %


> %      *See GUI Options on GUIDE's Tools menu.  Choose "GUI allows only one
> %      instance to run (singleton)".
> %
> % See also: GUIDE, GUIDATA, GUIHANDLES

> % Edit the above text to modify the response to help PRModelGUI

> % Last Modified by GUIDE v2.5 06-May-2017 20:59:14

> % Begin initialization code - DO NOT EDIT
`gui_Singleton = 1;`
`gui_State = struct('gui_Name',       mfilename, ...`
                   `'gui_Singleton',  gui_Singleton, ...`
                   `'gui_OpeningFcn', @PRModelGUI_OpeningFcn, ...`
                   `'gui_OutputFcn',  @PRModelGUI_OutputFcn, ...`
                   `'gui_LayoutFcn',  [] , ...`
                   `'gui_Callback',   []);`
`if nargin && ischar(varargin{1})`
    `gui_State.gui_Callback = str2func(varargin{1});`
`end`

`if nargout`
    `[varargout{1:nargout}] = gui_mainfcn(gui_State, varargin{:});`
`else`
    `gui_mainfcn(gui_State, varargin{:});`
`end`
> % End initialization code - DO NOT EDIT


> % --- Executes just before PRModelGUI is made visible.
`function PRModelGUI_OpeningFcn(hObject, eventdata, handles, varargin)`
> % This function has no output args, see OutputFcn.
> % hObject    handle to figure
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)
> % varargin   command line arguments to PRModelGUI (see VARARGIN)

> % Choose default command line output for PRModelGUI
`handles.output = hObject;`

> % Update handles structure
`guidata(hObject, handles);`

> % UIWAIT makes PRModelGUI wait for user response (see UIRESUME)
> % uiwait(handles.figure1);


> % --- Outputs from this function are returned to the command line.
`function varargout = PRModelGUI_OutputFcn(hObject, eventdata, handles) `
> % varargout  cell array for returning output args (see VARARGOUT);
> % hObject    handle to figure
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)

> % Get default command line output from handles structure
`varargout{1} = handles.output;`

> %% choose image 
> % --- Executes on button press in pushbutton1.
`function pushbutton1_Callback(hObject, eventdata, handles)`
> % hObject    handle to pushbutton1 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)

`handles.output = hObject;`

`[path, user_cancelled] = imgetfile(); `

`if user_cancelled`
    `msgbox(sprintf('Error'),'Error','Error');`
    `return`
`end`

`handles.img = imread(path);`
`assignin('base', 'image', handles.img);`

`imshow(handles.img, 'Parent', handles.axes1);`
`guidata(hObject, handles);`

> %% classify 
> % this will allow you to choose the PR Model file
> % --- Executes on button press in pushbutton1.
`function pushbutton2_Callback(hObject, eventdata, handles)% `
> % hObject    handle to pushbutton1 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)

`handles.output = hObject;`

 `cnnMatFile = fullfile(uigetfile({'*.*'}));`

 `assignin('base', 'cnnMatFile', cnnMatFile);`
 
  
 `handles.net =load(cnnMatFile);`
 `handles.net = handles.net.convnetTransfer;`
 `assignin('base','net', handles.net);`
 

 `handles.im = im2uint8(imresize(handles.img,[227 227],'bilinear')) ;`
 
 `[handles.label, handles.score] = classify(handles.net,handles.im ) `
 `handles.classScore = handles.score(handles.label);`
  
 `imshow(handles.im,'Parent',handles.axes1);`
 
 `set(handles.edit1, 'String', char(handles.label));`
 `set(handles.edit3,'String', double(handles.classScore));`

 
`guidata(hObject, handles);`



`function edit1_Callback(hObject, eventdata, handles)`
> % hObject    handle to edit1 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)
> % Hints: get(hObject,'String') returns contents of edit1 as text
> %        str2double(get(hObject,'String')) returns contents of edit1 as a double


> % --- Executes during object creation, after setting all properties.
`function edit1_CreateFcn(hObject, eventdata, handles)`
> % hObject    handle to edit1 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    empty - handles not created until after all CreateFcns called

> % Hint: edit controls usually have a white background on Windows.
> %       See ISPC and COMPUTER.
`if ispc && isequal(get(hObject,'BackgroundColor'), get(0,'defaultUicontrolBackgroundColor'))`
    `set(hObject,'BackgroundColor','white');`
`end`



`function edit2_Callback(hObject, eventdata, handles)`
> % hObject    handle to edit2 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)

> % Hints: get(hObject,'String') returns contents of edit2 as text
> %        str2double(get(hObject,'String')) returns contents of edit2 as a double


> % --- Executes during object creation, after setting all properties.
`function edit2_CreateFcn(hObject, eventdata, handles)`
> % hObject    handle to edit2 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    empty - handles not created until after all CreateFcns called

> % Hint: edit controls usually have a white background on Windows.
> %       See ISPC and COMPUTER.
`if ispc && isequal(get(hObject,'BackgroundColor'), get(0,'defaultUicontrolBackgroundColor'))`
    `set(hObject,'BackgroundColor','white');`
`end`



`function edit3_Callback(hObject, eventdata, handles)`
> % hObject    handle to edit3 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    structure with handles and user data (see GUIDATA)

> % Hints: get(hObject,'String') returns contents of edit3 as text
> %        str2double(get(hObject,'String')) returns contents of edit3 as a double


> % --- Executes during object creation, after setting all properties.
`function edit3_CreateFcn(hObject, eventdata, handles)`
> % hObject    handle to edit3 (see GCBO)
> % eventdata  reserved - to be defined in a future version of MATLAB
> % handles    empty - handles not created until after all CreateFcns called

> % Hint: edit controls usually have a white background on Windows.
> %       See ISPC and COMPUTER.
`if ispc && isequal(get(hObject,'BackgroundColor'), get(0,'defaultUicontrolBackgroundColor'))`
    `set(hObject,'BackgroundColor','white');`
`end`
