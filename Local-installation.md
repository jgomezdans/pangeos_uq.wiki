A local installation is also possible. Two options are available:

## You **already have** Mamba/Conda/Anaconda installed on your system


## You **don't have** Mamba/Conda/Anaconda installed on your system
1. There is [information on installing mambaforge](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html).
2. But this mainly boils down to:
   a. Download the install box, which you can read in here:

| OS      | Architecture                  | Minimum Version  | Download  |
| --------|-------------------------------|------------------|-----------|
| Linux   | x86_64 (amd64)                | glibc >= 2.17    | [Miniforge3-Linux-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh) |
| OS X    | x86_64                        | macOS >= 10.13   | [Miniforge3-MacOSX-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-x86_64.sh) |
| OS X    | arm64 (Apple Silicon) `(***)` | macOS >= 11.0    | [Miniforge3-MacOSX-arm64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh) |
| Windows | x86_64                        | Windows >= 7     | [Miniforge3-Windows-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe) |
   b. Run the install package
   c. Download and unpack the course contents into a folder (you can [download them from here](https://github.com/jgomezdans/pangeos_uq/archive/refs/heads/main.zip))
3. Go into the course contents and type the following command:
`conda create env -f environment.yml` (or `mamba create env -f environment.yml`).
4. This will start the mamba/conda utility start thinking about what packages it needs etc.
5. After a while, it will download and get installed
6. Once it's done, restart the shell (close and open the terminal window), and type
`mamba activate pangeos_uq`
7. Go to the notebooks folder, and type
`jupyter lab`

The browser will probably launch with the contents. 