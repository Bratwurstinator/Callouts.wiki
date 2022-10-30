C# Definition:
```cs
public class CalloutConstantByNeedDef : Def
{
    public NeedDef needDef;
    public float needLevel;
    public bool aboveLevel;
    public string name;
    public string value;
}
```
This Constant evaluates to `value` if the Pawn's specified Need is above the specified `needLevel` and `aboveLevel` is true, or if the Pawn's specified Need is below the specified `needLevel` and `aboveLevel` is false.

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByNeedDef>
    <defName>CalloutsExpanded_Unhappy</defName>
    <needDef>Mood</needDef>
    <needLevel>0.5</needLevel>
    <aboveLevel>false</aboveLevel>             
    <name>UNHAPPY</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByNeedDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Drafted"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(UNHAPPY==true)->Ooh, i need a pint.</li>
    </value>
</Operation>
```