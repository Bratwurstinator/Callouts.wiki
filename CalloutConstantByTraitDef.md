CS Definition:    
```cs
public class CalloutConstantByTraitDef : Def
{
    public List<TraitDef> traits = new List<TraitDef>();

    public string name;
    public string value;
}
```
This Constant evaluates to `value` if the Pawn has a Trait matching one of the TraitDefs    

Example XML Constant:
```xml
<CM_Callouts.CalloutConstantByTraitDef>
    <defName>CM_Callout_MildTraits</defName>
    <traits>
        <li>Kind</li>
        <li>Wimp</li>
    </traits>
    <name>MILD</name>
    <value>true</value>
</CM_Callouts.CalloutConstantByTraitDef>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Attack_Common"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(MILD==true)->I didn't want this</li>
    </value>
</Operation>
```