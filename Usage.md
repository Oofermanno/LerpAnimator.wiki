LerpAnimator has many use cases, you can use it to Lerp C0's, CFrame's, and Vector3's.


To use LerpAnimator, It's very simple! Just start out by requiring the module and creating a data model like such example below.

`
local Animator = require(game:GetService("ServerScriptService").Animator)
local presets = Animator:loadPresets()
local datamodel = Animator.datamodel()
`

After this, You will want to either directly type your properties out inside of a table inside of the parenthesis, or you can take advantage of its OOP ( Object Oriented Programming) that LerpAnimator Possesses, Examples are as follows.

`
local Animator = require(game:GetService("ServerScriptService").Animator)
local presets = Animator:loadPresets()
local datamodel = Animator.datamodel()
datamodel:transformSize(true)
datamodel:setValue(Vector3.new(5.968,5.968,5.857))
datamodel:setPart(workspace.Part)
datamodel:setSpeed(presets.Smooth)
datamodel:setWeldStatus(false)


`

That example will scale a part to the Vector3 Specified and will scale it at the preset Speed Smooth which is (0.01)

it Looks like this.

![](https://streamable.com/jc4hd0)