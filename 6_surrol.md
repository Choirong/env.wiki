1. 
Quick fix: try to add this line to baselines/run.py (at line 52)
_game_envs['custom_type']={'myenv-v0'}

2. surrol issue
HOW to test training of environment #1

3. edit render_mode -> render.mode

4. (complete code)
Don't have to register env cause surrol have gym file and code already.
Do not import in gym folder, import tasks .py caus it is child class from gym class.

~~~python
from surrol.tasks.needle_regrasp_bimanual import NeedleRegrasp
from stable_baselines3 import PPO

# env = gym.make("NeedleRegrasp")
env = NeedleRegrasp(render_mode ='human')
model = PPO("MultiInputPolicy", env, verbose=1)
model.learn(total_timesteps=10_000)

obs = env.reset()
for i in range(1000):
    action, _states = model.predict(obs, deterministic=True)
    obs, reward, done, info = env.step(action)
    env.render()
    if done:
      obs = env.reset()

env.close()
~~~

# SB3 doesn't work problem
Error:
runtimeerror: cuda error: no kernel image is available for execution on the device
CUDA kernel errors might be asynchronously reported at some other API call,so the stacktrace below might be incorrect.
CUDA launch blocking 1

How solve it:
https://pytorch.org/get-started/locally/
enter this site and set compute platform same as my computer(You can check your cuda version with "nvidia-smi")
and then I ran this code at shell
~~~shell
conda install pytorch torchvision torchaudio cudatoolkit=11.6 -c pytorch -c conda-forge
~~~