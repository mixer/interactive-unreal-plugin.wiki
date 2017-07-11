### Description
Interface for Mixer Interactivity features. Exposes user authentication, state control, and remote events for consumption by C++ game code.

### Methods
**Get**   
*Description*     
A singleton-like access to this module's interface. This is purely for convenience. Be aware of calling this during the shutdown phase. Your module might have been unloaded already.

*Returns*   
IMixerInteractivityModule 
Returns singleton instance, loading the module on demand if needed

### Properties
**IsAvailable**    
Checks to see if this module is loaded and ready.  It is only valid to call Get() if IsAvailable() returns true.

*Return*   
bool    
True if the module is loaded and ready to use.

### Events

### Remarks