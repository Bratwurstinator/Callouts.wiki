C# Definition:
```cs
public class CalloutConstantByHediffDef : Def
{
    public List<HediffDef> hediffDefs = new List<HediffDef>();
    public string name;
    public string value;
}
```
This Constant evaluates to `value` if the Pawn has a Hediff with a HediffDef included in `hediffDefs`

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByHediffDef>
    <defName>CalloutsExpanded_Mechanites</defName>
    <hediffDefs>
        <li>Scaria</li>
    </hediffDefs>
    <name>SCARIA</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByHediffDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Melee_Attack"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(SCARIA==true)->FLESH, FLESH, FREE FLEEEEESH</li>
    </value>
</Operation>
```