It is important to keep each part (and module) of a project separate and not mix them together.  
To achieve this, it is helpful to create a clear structure or hierarchy.  

A good hierarchy could look like:
>- **Backend** - 
>	- ...
>- **Frontend** - 
>	- **Assets**
>		- **Art**
>			- **Materials**
>			- **Models**
>			- **Shaders**
>			- **Sprites**
>			- **Textures**
>		- **Code**
>			- **Editor** - code for editor stuff like custom windows and etc.
>			- **Runtime** - code for runtime logic
>				- **Meta** - meta part of app (e.g. UI menu)
>				- **Core** - 
>			- **Infrastructure** - 
>                       - **Utilities** - 
>		- **Settings** - project settings (e.g. lighting settings, import presets, etc.)
>		- **...**
>- **Shared** - shared code for front and back developers (models, requests, etc.)