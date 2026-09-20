Welcome to the winFire wiki!
This is a project to develop a primarily agentless, auto learning, MFA on-demand enforcement and micro-segmentation product.

I am primarily focusing on windows and active directory domains first because it simplifies machine discovery and enrollment and allows for pure winRM and powershell remoting to control the firewall and mfa prompting.

Machines when found and credentials tested will go into a 30 day learning mode (configurable) , where it monitors the firewall traffic at the control plane and dynamically build a policy for that machine.  At the end of learning the policy is applied and new rule are only applied when the policy is manually updated or the machine is placed into learning mode again.  There is also a progressive learning feature that allows for static learning for a period then dynamically updated learning mode for a period allowing testing / verification of policy and enforcement while still training.

MFA prompting is controlled via winRM creating a instant run scheduled task on the client machine opening the browser and pointing it to the mfa portal with additional user session information. Once MFA verification is complete winRM creates a temporary firewall exception for that service until the admin specified time expires.  No secret sauce just using built-in windows winrm and scheduling to pop the prompts.

More to come...