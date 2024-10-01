A local installation is also possible. Two options are available:
* If you **DON'T have** Mamba/Conda/Anaconda installed on your system
    * Go to point 1 below!
* If you **DO have** Mamba/Conda/Anaconda installed on your system
    * You can start at point 3 below!

## You **don't have** Mamba/Conda/Anaconda installed on your system
1. There is [information on installing mambaforge](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html).
2. But this mainly boils down to:
   a. Download the install box, which you can read in here:
   b. Run the install package

| OS      | Architecture                  | Minimum Version  | Download  |
| --------|-------------------------------|------------------|-----------|
| Linux   | x86_64 (amd64)                | glibc >= 2.17    | [Miniforge3-Linux-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh) |
| OS X    | x86_64                        | macOS >= 10.13   | [Miniforge3-MacOSX-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-x86_64.sh) |
| OS X    | arm64 (Apple Silicon) `(***)` | macOS >= 11.0    | [Miniforge3-MacOSX-arm64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh) |
| Windows | x86_64                        | Windows >= 7     | [Miniforge3-Windows-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe) |

From here, you have happily installed Mamba/Conda on your system, and can continue from point (3) below!

## You **already have** Mamba/Conda/Anaconda installed on your system

3. Download and unpack the course contents into a folder (you can [download them from here](https://github.com/jgomezdans/pangeos_uq/archive/refs/heads/main.zip))

4. Go into the course contents and type the following command:
`conda create env -f environment.yml` (or `mamba create env -f environment.yml`).
5. This will start the mamba/conda utility start thinking about what packages it needs etc.
6. After a while, it will download and get installed
7. Once it's done, restart the shell (close and open the terminal window), and type
`mamba activate pangeos_uq`
8. Go to the notebooks folder, and type
`jupyter lab`

The browser will probably launch with the contents. 