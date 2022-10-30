## How do Callouts work?
Whenever certain things happen in game, Callouts evaluates the appropriate rule packs to come up with a witty remark for your pawns to say.
To do this, it uses the RimWorld RulePackDef system. An example for a possible rule would be    
`<li>rule(MILD!=true)->I'll see you in hell[callout_potential_insult]</li>`    
from the RulePack CM_Callouts_RulePack_Attack_Common.    
    
This rule means that any Pawn that is not 'MILD' can scream 'I'll see you in hell', potentially followed by an insult when attacking a foe.    
The constant 'MILD' evaluates to true if the Pawn is Kind or a Wimp, as defined in the document at     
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
