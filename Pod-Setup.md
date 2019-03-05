# Pod activation
omnipy cannot activate a pod at the moment (feature in testing, coming soon) you have to activate the pod with the pdm. This is done as the usual pod activation sequence, i.e. fill the pod with insulin, run the activation commands through the pdm and once it shows basal rate and everything running, that's it.

## **!!! Warning !!!**
If you want to simultaneously run a pod for testing with omnipy, but also **run a second pod** for yourself to be controlled by the PDM, read carefully:

### If you have a second PDM
That's straightforward. Just use the pdm that is not controlling the "live-pod" (the one on your body) to activate the test-pod.

### If you don't have a second PDM
1) You don't have any running pods (in between pod change or else): First activate the test-pod, then follow the procedure below to register it for omnipy. After this is done, deregister the pod from pdm by choosing deactivate while the test-pod is not in the range of pdm. After clicking "deactivate anyway" you can initialize your live-pod.

2) You have a running live-pod on you and want to keep it running: There is nothing you can do, you MUST wait until the pod needs replacing. If the pod is dead at the time of replacing, see option 1. If it's still working but you still need to change it (bad site, not enough insulin) then go to option 3.

3) You have a running pod on you and want to use it for testing: Take the pod out but don't deactivate it! Follow the omnipy registration procedure below for this pod. After it's done deregister the pod from the pdm as described in option 1. And activate and attach your new live-pod afterwards.

# Registering a pod in omnipy

Login to your raspberry pi with ssh and then change to the omnipy installation directory via:

```cd omnipy```

Now run the following command (note the . at the beginning of the command)

```./omni.py readpdm```

The command will enter a waiting state and will wait to hear from the PDM. Now take the PDM out, turn it on and make sure it retrieves the status of the POD. The command you have entered should return.. <to be completed>