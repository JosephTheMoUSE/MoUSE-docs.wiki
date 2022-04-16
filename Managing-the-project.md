1. [Project initialisation](#project-initialisation)
2. [Changing the active project](#changing-the-active-project)
    1. [Initialising new project](#initialising-new-project)
    2. [Loading existing project](#loading-existing-project)
## Project initialisation
When the application is started for the first time an _App initialisation window_ is opened. 

![App initialisation window.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/p_manager__screen_0.PNG)

Click the _New Project_ button to initialise project creation. Project creation consists of 3 steps:
* Provide basic information about the experiment. This includes:
    * Project Name - a name that will allow you to identify the project.
    * Experiment Date - date of the experiment.
    * Note - (optional) additional information about the experiment.

    ![Project creation window 1/3.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/p_manager__screen_1_filled.PNG)
    
    After providing the information click the _Next_ button.
* Load audio files. This can be achieved in two ways:
    * Click the _load files_ button to select audio files that should be loaded.
    * Click the _load folder_ button to select a folder of audio files that should be loaded.
    
    ![Project creation window 2/3.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/p_manager__screen_2_clean.PNG)


    Important notes: 
    * Audio files can be added to the project only at this step!
    * Take caution when loading many files. Assuming that 8GB of RAM are available, it is recommended to load recordings of total length not exceeding 300s.
* Finish project creation. Make sure that the number of loaded audio files is correct (after the files are loaded the text _Loaded * audio files_ should be displayed) and click the _Finish_ button.

    ![Project creation window 3/3.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/p_manager__screen_2_filled.PNG)

## Changing the active project
Outside of special situations (e.g., first start of the application, corrupted project data) when the application starts it opens the last active project. To create a new project or load an already existing project follow instructions from the [Initialising new project](#initialising-new-project) and [Loading existing project](#loading-existing-project) sections.
### Initialising new project
Option to create a new project can be found under _File -> New project_ as presented below. Details about the project creation can be found in the Project initialisation section.

![Creating new project.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/select_new_project.PNG)


### Loading existing project
Option to load an existing project can be found under _File -> Load project_ as presented below. 

![Creating new project.](https://github.com/JosephTheMoUSE/MoUSE-docs/blob/main/images/select_load_project.PNG)

This action opens a new window with a list of existing projects (if the list is empty it means that only the currently active project was created). To load the project first click the project that should be loaded. After the project is active, the _Load Project_ button should be enabled. Click the _Load Project_ button to load the project.


TODO: Add images for the last step.
