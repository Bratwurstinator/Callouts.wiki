C# Definition:
```cs
public class CalloutConstantByHediffStage : Def
{
    public List<HediffAndStage> hediffsAndStages = new List<HediffAndStage> ();
    public string name;
    public string value;
}
public class HediffAndStage
{
    public HediffDef hediffDef;
    public int stage;
}
```
This Constant evaluates to `value` if the Pawn has a Hediff with any specified HediffDef and Stage pair as listed in `hediffsAndStages`

Example XML Constant
```xml
<CalloutsExpanded.CalloutConstantByHediffStage>
    <defName>CalloutsExpanded_ExtremeInfection</defName>
    <hediffsAndStages>
        <li>
            <hediffDef>WoundInfection</hediffDef>
            <stage>2</stage>
        </li>
        <li>
            <hediffDef>WoundInfection</hediffDef>
            <stage>3</stage>
        </li>
    </hediffsAndStages>
    <name>EXTREMEINFECTION</name>
    <value>true</value>
</CalloutsExpanded.CalloutConstantByHediffStage>
```

Example Patch:
```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/RulePackDef[defName="CM_Callouts_RulePack_Drafted"]/rulePack/rulesStrings</xpath>
    <value>
        <li>rule(EXTREMEINFECTION==true)->You really expect me to put up a fight?</li>
    </value>
</Operation>
```