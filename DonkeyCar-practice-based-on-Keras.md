I'm working on a project of the donkeycar to mock the behavior of ADAS. 
What I need to do is:
1. learn the Donkeycar framework : http://docs.donkeycar.com/guide/install_software/#install-donkeycar-on-linux
   ```login to my linux machine
    sudo apt-get install virtualenv build-essential python3-dev gfortran libhdf5-dev
    virtualenv env -p python3
    source env/bin/activate
    pip install tensorflow==1.5.0    
    git clone https://github.com/wroscoe/donkey donkeycar
    cd donkeycar
    pip install -e .
    donkey createcar ~/mycar 
    cp input data to ~/mycar/data
    python ~/mycar/manage.py train --model ~/mycar/models/mypilot
    

   ```
* > tensorflow 1.8.0 version will give me the error :Illegal instruction (core dumped) after running import tensorflow https://github.com/tensorflow/tensorflow/issues/17411 
* > You may have to use python3.5 above version to make sure donkeycar works
* > At the end of the training, you will got a model named mypilot
2. Keras IO : https://keras.io/ 
3. Donkeycar's project : https://github.com/tolgaijin/donkeycar , this is the source code , will be download automatically when running the command line : pip install -e .
4. I'm using cpu version to train my model, and the files parameter which I'm monitoring 👍 
You can find them in this repo: https://github.com/Jennychen66/pinerepo/tree/master/donkeycar 