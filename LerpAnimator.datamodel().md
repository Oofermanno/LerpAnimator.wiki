LerpAnimator.datamodel() is a function that allows you to create a data model to which you can apply properties and then run with LerpAnimator.new() to play an animation, data models have many sub-functions, which shall be described underneath.

          --[[ \\ SETTERS // ]]--


> datamodel:setPart() -- Sets a part to be used by the datamodel.
> datamodel:setValue() -- Sets CFrame/Vector Goal
> datamodel:transformSize() -- true/false, declares whether or not the animation should change size instead of positional values.
> datamodel:setWeldStatus() -- true/false, declares whether or not the part is a Weld.
> datamodel:setSpeed() -- Number value between 0-1, Declares the frame speed.

         --[[ \\ GETTERS // ]]--

> datamodel:getPart() -- Returns the part used by a datamodel
> datamodel:getValue() -- Returns the CFrame/Vector Goal.
> datamodel:isTransformingSize() -- Returns true/false, based on whether or not size will change instead of positional values.
> datamodel:getWeldStatus() -- Returns true/false, based on whether or not the object is a weld.
> datamodel:getSpeed() -- Returns movement speed.
