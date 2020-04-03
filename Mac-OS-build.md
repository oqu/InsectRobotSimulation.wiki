# Folder structure

Pick a folder : /work/dev

* cinder_master : cinder repo (master branch)
* cinder_master/blocks/Cinder-ImGui : Cinder-ImGui repo
* cinder_projects/InsectRobotSimulation : this repo

# Build everything

```bash
cd /work/dev

# Create folder for cinder projects
mkdir cinder_projects

# Clone Cinder (my fork to get Serial fix)
git clone --recursive https://github.com/oqu/Cinder.git cinder_master

# Clone Cinder-ImGUI
cd cinder_master/blocks
git clone --recursive https://github.com/paulhoux/Cinder-ImGui.git

# Build cinder and remove support of included ImGui
cd /work/dev/cinder_master
mkdir build
cd build
cmake -DCINDER_DISABLE_IMGUI=1 ..


# Clone this repo
cd /work/dev/cinder_projects
git clone  https://github.com/oqu/InsectRobotSimulation.git

# Build
mkdir build
cd build
cmake ..
```

