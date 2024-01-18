Welcome to the frc-2024 wiki!

Here's the steps on how to add a new subsystem!
       Note: since you need all of these steps, you might see some red as you go along. Don't worry! It's okay (probably) until the end of the 
       steps.

1. Create your map file
  * Make sure you implement LoggableMap<mapName.Data>
  * This should include all hardware-specific objects, the map declaration with objects inside, the map declaration with objects as arguments, 
    updateDate(), and LoggableInputs

2. Create your subsystem file
  * Make sure you extend LoggedSubsystem<Data, mapName>
  * Make a constructor for your subsystem, putting in the map as an argument and calling the superconstructor ( super(new Data(), mapName) )
  * Make sure your have reset, safeState, and periodic
     * Periodic should have super.periodic() inside!

3. Add your subsystem to your "robotName"Map as a constructor, passing in all hardware-related objects and terms for them 

4. Declare your subsystem in Robot.java

