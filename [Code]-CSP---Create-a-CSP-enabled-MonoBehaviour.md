This is a very easy task to do and can be introduced to any existing behaviours of yours without much efford.

It works by decorating your class with a bunch of attributes. But have no fear. During your games run-time the required data was already parsed from the attributes and no further attributes need to be read, making sure the CSP is sufficiently fast for small and large scale setups as well.

So, lets suppose we have a MonoBehaviour FuncLamplight which is a script managing a light object.

	public class FuncLamplight : MonoBehaviour {
		public Light managedLight;
		
		public void Toggle() {
			managedLight.active = !managedLight.active;
		}
		
		public void TurnOn() {
			managedLight.active = true;
		}
		
		public void TurnOff() {
			managedLight.active = false;
		}
	}

This is where we're going to start.

First we want to expose the methods to handle the light to the CSP so we can later hook them up in the editor.
We do that by adding attributes to describe these methods. These will be the Inputs we've talked about in the introduction.
All CSP attributes are in the `Playblack.Csp` namespace.

	public class FuncLamplight : MonoBehaviour {
		public Light managedLight;
		
		[InputFunc("Toggle")]
		public void Toggle() {
			managedLight.active = !managedLight.active;
		}
		
		[InputFunc("TurnOn")]
		public void TurnOn() {
			managedLight.active = true;
		}
		
		[InputFunc("TurnOff", DisplayName = "Make it Dark")]
		public void TurnOff() {
			managedLight.active = false;
		}
	}

So we added InputFunc attributes to each method we want to expose. The first argument to pass to that attribute is the method name. It has to be the name of the method this attribute decorates (that may change in the future).
Additionally you can specify a display name. That is what is shown in the UI when selecting input funcs. If you did not specify a display name, the method name will be used instead, which is fine most of the time.

So much about the inputs we can invoke on this "FuncLamplight". But what about the output events we want this script to fire?
For that we need to do two things. First, we will decorate the class with an attribute describing all outputs it can fire. This is so the CSP Editor knows which outputs to show to you, not more. If you fire an output that's not in this list, you can't assign inputs to it (as it wouldn't show up in-editor).


	[OutputAware("OnToggle", "OnTurnOn", "OnTurnOff")]
	public class FuncLamplight : MonoBehaviour {
		public Light managedLight;
		
		[InputFunc("Toggle")]
		public void Toggle() {
			managedLight.active = !managedLight.active;
		}
		
		[InputFunc("TurnOn")]
		public void TurnOn() {
			managedLight.active = true;
		}
		
		[InputFunc("TurnOff", DisplayName = "Make it Dark")]
		public void TurnOff() {
			managedLight.active = false;
		}
	}

Okay, so there is the OutputAware attribute. You provide a list with named outputs to it. The name can really be anything that fits into a string. 

As a side note: Lets say you want to extend the FuncLamplight like this:
`class FuncFlickeringLight : FuncLamplight {}` you can attach another OutputAware attribute and the editor will show you outputs from the base class (and its base class and so forth) too.

Lets go and fire these outputs then because without actually firing them, nothing will really happen.

	[OutputAware("OnToggle", "OnTurnOn", "OnTurnOff")]
	public class FuncLamplight : MonoBehaviour {
		public Light managedLight;
		
		[InputFunc("Toggle")]
		public void Toggle() {
			this.FireOutput("OnToggle");
			managedLight.active = !managedLight.active;
		}
		
		[InputFunc("TurnOn")]
		public void TurnOn() {
			this.FireOutput("OnTurnOn");
			managedLight.active = true;
		}
		
		[InputFunc("TurnOff", DisplayName = "Make it Dark")]
		public void TurnOff() {
			this.FireOutput("OnTurnOff");
			managedLight.active = false;
		}
	}

Okay so what we did now is to invoke a mystical Method `this.FireOutput("OutputName")` in places where it makes sense for them to be fired. We named all these outputs in the OutputAwareAttribute already.

The FireOutput is an extension method that can also be found in the `Playblack.Extensions` namespace. It removes a bit of plumbing code and makes the whole practice of firing outputs more intuitive.

What it does is it sends a message via the unity messaging system called `InternalFireOutput`. This method exists on the `SignalProcessor` component and does all signal routing behind the scenes.

That, in turn, means that deactivated `SignalProcessor` components will not receive the signals.

And that already concludes writing CSP enabled scripts.