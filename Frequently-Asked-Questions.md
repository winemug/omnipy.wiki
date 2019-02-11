### What is omnipy? ###
It's a REST enabled HTTP API that allows the user to communicate with the Omnipod insulin delivery system and perform actions on it programmatically.

### What can you do with omnipy? ###
* Reading the status of a pod
* Delivering an immediate bolus
* Cancelling bolus delivery
* Setting a temporary basal rate
* Cancelling a temporary basal rate

### What are the limitations? ###
* You cannot activate a pod<br/>
You need to activate a pod with the PDM as usual. Once the activation is complete and pod is attached and running, you can let omnipy take over.

* You cannot deactivate a pod<br/>
Just take the pod off. If you can't take it off right away, you can still stop insulin delivery via a temp basal setting of 0U/h.

* You cannot give an extended bolus<br/>
You can set well calculated temporary basal rates as a workaround

* You cannot change the programmed basal rate<br/>
Same workaround with the extended bolus. The basal rate remains the same throughout pod's lifetime as defined in the profile that was active on the PDM during pod activation.

### Why do I need a raspberry pi, can't the phone connect directly to the RileyLink?
Yes it can, if you write the software for it.

omnipy initially was not built around RileyLink and AndroidAPS. Instead it was using a USB radio to communicate with the OmniPod. This was at a time when I was experimenting with the protocol and wasn't utilizing any artificial pancreas system. Therefore neither an android device was needed nor the RileyLink. I have then added AndroidAPS to create a proof of concept. It became useful so I switched from the USB radio to RileyLink as the USB radio implementation was unstable.

As a prototype it provides a test environment for me to carry out experiments to help my main two projects [OmniCore](https://github.com/winemug/OmniCore) and [OmniESP](https://github.com/winemug/OmniESP) where I'm working on a user-friendly artificial pancreas system, with ironically as few components and dependencies as possible. 

### Will this make the pods last shorter/longer? ###
...

### If this is incomplete and not well designed..
_Why is it public?_<br/>
...

_Why not fix it / make it better?_<br/>
...
