C# Definition:
```cs
public class CalloutConstantByPawnkindDef : Def
{
    public List<PawnKindDef> pawnKindDefs = new List<PawnKindDef>();
    public string name;
    public string value;
}
```
This Constant evaluates to `value` if the defName of the Pawn's PawnkindDef matches one of the defNames in `pawnKindDefs`

Example XML Constant:
```xml
<CalloutsExpanded.CalloutConstantByPawnkindDef>
    <defName>CalloutsExpanded_Pirates</defName> 
    <pawnKindDefs>
        <li>Drifter</li>
        <li>Thrasher</li>
        <li>Scavenger</li>
    </pawnKindDefs>
    <name>PIRATE</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByPawnkindDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Attack_Common"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(PIRATE==true,p=100)->OOH THEY'LL HAVE TO GLUE YOU BACK TOGETHER! IN HELL!</li>
        <li>rule(PIRATE==true)->Arr, i'll get your booty!</li>
    </value>
</Operation>
```