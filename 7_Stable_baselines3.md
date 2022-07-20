# pytorch and cuda version
1. make a new virtualenv
2. execute this cope on shell
https://pytorch.org/get-started/previous-versions/
~~~shell
conda install pytorch==1.11.0 torchvision==0.12.0 torchaudio==0.11.0 cudatoolkit=11.3 -c pytorch
~~~

3. register env
come in : https://github.com/med-air/SurRoL/issues/1
execute same : https://stackoverflow.com/questions/52727233/how-can-i-register-a-custom-environment-in-openais-gym

3-1. gym upgrade
~~~linux
pip install gym --upgrade
~~~

4. robotics toolbox module
https://pypi.org/project/roboticstoolbox-python/

5. render_mode => render.mode