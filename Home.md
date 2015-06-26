Welcome to the data-datadriven_api wiki!

### Tools Install:
    #from your working dir:

    mkdir tools
    export TOOLSPATH=`pwd`/tools
    export PYTHONPATH=$TOOLSPATH/lib/python2.7/site-packages
    export PATH=$PATH:$TOOLSPATH/bin
    git clone https://github.com/AgoraV2/devtools-codegen.git devtools/codegen
    cd devtools/codegen
    git checkout origin/Agora -b Agora
    python setup.py install --prefix=$TOOLSPATH
    ajcodegen-compile.py
    cd -
    
### Sources Install:
    #from your working dir:
    
    git clone https://github.com/AgoraV2/data-datadriven_api data/datadriven_api
    git clone https://github.com/AgoraV2/core-alljoyn.git core/alljoyn
    cd data/datadriven_api; git checkout origin/Agora -b Agora; cd -
    cd core/alljoyn; git checkout origin/Agora -b Agora; cd -
    cd -
    
### Build:
    #from your working dir:

    cd data/datadriven_api
    export PYTHONPATH=$TOOLSPATH/lib/python2.7/site-packages
    export PATH=$PATH:$TOOLSPATH/bin
    scons -j4 WS=off
    cd -

### Execute:
    #from your working dir:

    cd data/datadriven_api
    export DISTPATH=`pwd`/build/linux/x86/debug/dist
    export LD_LIBRARY_PATH=$DISTPATH/datadriven_cpp/lib:$DISTPATH/cpp/lib
    $DISTPATH/datadriven_cpp/bin/samples/agora myDeviceName