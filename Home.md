Welcome to the data-datadriven_api wiki!

### Tools Install:
    [TBD]

### Install:

    git clone git@github.com:AgoraV2/data-datadriven_api.git data/datadriven_api
    git clone git@github.com:AgoraV2/core-alljoyn.git core/alljoyn
    cd data/datadriven_api; git checkout origin/Agora -b Agora; cd -
    cd core/alljoyn; git checkout origin/Agora -b Agora; cd -
    cd data/datadriven_api
    datadriven_api>
    
### Build:
    from datadriven_api
    export PYTHONPATH=$TOOLSPATH/lib/python2.7/site-packages
    export PATH=$PATH:$TOOLSPATH/bin
    scons -j4 WS=off

### Execute:
    from datadriven_api
    export DISTPATH=`pwd`/build/linux/x86/debug/dist
    export LD_LIBRARY_PATH=$DISTPATH/datadriven_cpp/lib:$DISTPATH/cpp/lib
    $DISTPATH/datadriven_cpp/bin/samples/agora myDeviceName