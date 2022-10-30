This new RulePack consists of a pair of RulePackDefs: `CalloutsExpanded_RulePack_Trade_Initiated` and `CalloutsExpanded_RulePack_Trade_Received`.    
These RulePackDefs correspond to the Callouts of the Initiator and the Receiver of the Trade respectively.    
They offer a new Constant RECIPIENT_TraderKindDef, which corresponds to the DefName of the Traders' TraderKindDef.    
    
Example XML:    
```xml
<RulePackDef>
    <defName>CalloutsExpanded_RulePack_Trade_Initiated</defName>
    <include>
        <li>CM_Callouts_Common</li>
    </include>
    <rulePack>
        <rulesStrings>
            <li>rule(MILD==true)->Nice doing business with you</li>
            <li>rule(MILD!=true)->That cost us an [callout_noun_bodypart_external] and an [callout_noun_bodypart_internal]</li>
            <li>rule(SPICY==true)->Don't let the door hit you on the way out, [callout_noun_orifice]hole</li>
        </rulesStrings>
    </rulePack>
</RulePackDef>

<RulePackDef>
    <defName>CalloutsExpanded_RulePack_Trade_Received</defName>
    <include>
        <li>CM_Callouts_Common</li>
    </include>
    <rulePack>
        <rulesStrings>
            <li>rule(MILD==true)->Fortune smiles upon this meeting</li>
            <li>rule->Lamp oil. Rope? Bombs? You want it? It's yours my friend.</li>
            <li>rule(MILD!=true)->Sorry [INITIATOR_label], I can't give credit. Come back when you're a little.... mmmmm Richer!</li>
            <li>rule(SPICY==true)->Some come to buy, but others come to steal. We show no mercy to thieves</li>
            <li>rule(RECIPIENT_TraderKindDef==Caravan_Neolithic_WarMerchant)->Bow and arrows for the mighty huntsman.</li>
            <li>rule(RECIPIENT_TraderKindDef==Caravan_Outlander_CombatSupplier)->The finest weapons and armor</li>
        </rulesStrings>
    </rulePack>
</RulePackDef>

```