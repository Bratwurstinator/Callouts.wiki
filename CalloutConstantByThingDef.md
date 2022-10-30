C# Definition:
```cs
public class CalloutConstantByThingDef : Def
{
    public List<ThingDef> thingDefs = new List<ThingDef>();
    public string name;
    public string value;
}
```
This Constant evaluates to `value` if the defName of the Pawn's ThingDef matches one of the defNames in `thingDefs`

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByThingDef> <!-- Adds an extra constant that's true or false based on ThingDef of the Pawn calling out -->
    <defName>CalloutsExpanded_BigCats</defName>
    <thingDefs>
        <li>Cougar</li>
    </thingDefs>
    <name>COUGAR</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByThingDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Attack_Common"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(COUGAR==true)->MEOW!</li>
        <li>rule(COUGAR==true)->MROW!</li>
        <li>rule(COUGAR==true,p=100)->GOUGAR :DDDDD</li>
    </value>
</Operation>
```