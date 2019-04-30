## Pod failures

The vast majority of pods last the full three days. There are however a small proportion of pod errors reported, mainly related to if you walk away from the rig mid-command. Such problems are likely to be common across all Omnipod DIY artificial pancreas setups, and have been minimised as far as possible in Omnipy. We are also open to making improvements based on feedback.

## Fault codes - full list

If you are unfortunate enough to get a pod failure (screamer) AndroidAPS will notify you of the fault code. [Nb for SSH users, this information is logged in the pod.json files in the /omnipy/data directory on the Pi].

The most comprehensive list of fault codes has been produced by Loop: see OmniKit/Model/FaultEventCode.swift lines 15-132 in [this link](https://github.com/ps2/rileylink_ios/commit/60e323259db176dcd20e19780bf7242404d96657#diff-540fe38a8683788662db675679dd8bccR227). Note that the codes in that code are given in hexadecimal rather than decimal. You can convert from one to the other with a simple google.

## More common fault codes

More common fault codes which you may encounter include:

49 - You walked to far away from your RL mid-comms - bad connection and the Pod gave up. [Loop call this insulinDeliveryCommandError="Incorrect pod state for command or error during insulin command setup"]

98 - Occlusion [Loop call this occlusionCheckTimeouts1="Occlusion check excess timeouts 1"]

106 - Occlusion [Loop call this occlusionCheckAboveThreshold="Occlusion check above threshold"]

128 - May relate to an incorrect time-offset in the pod. [Loop call this basalUnderInfusion="Basal under infusion"]
