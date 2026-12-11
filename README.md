# 3rdPassJOSMRules

> [!WARNING]
> **This repository is archived and no longer maintained.**
> The rules are now part of the [BetterWorkspace](https://github.com/Patrik-Br/BetterWorkspace-JOSM-plugin) JOSM plugin. Please install the plugin instead.
>
> If you previously added `MM_3rdPassValidationRules.mapcss` to JOSM, remove it under *Preferences → Data Validator → Tag checker rules*. This avoids duplicate warnings and outdated rules.


Set of JOSM rules for validation plugin suitable for 3rdpass validation. Please use also the [Missing Maps validation on HOT TM (HOT TM Validator Checker)](https://docs.google.com/document/d/1EhOof9iZ5E9yTe64IPqBy8FHSM9hC7j3MyTE9qSzt1Q/edit?usp=sharing) rules which are focused on regular validation.

These rules are throwing warning for:
- Residential area without node with place attribute
- Node with place attribute that is not inside a residential landuse **except place=isolated_dwelling**

<img width="304" height="89" alt="image" src="https://github.com/user-attachments/assets/4abc6ab2-8807-4b91-a2db-fe326bb659ec" />


To add these rules into your JOSM use https://raw.githubusercontent.com/MissingMaps/3rdPassJOSMRules/refs/heads/main/MM_3rdPassValidationRules.mapcss

<img width="1135" height="737" alt="How_to_add_validation_rules" src="https://github.com/user-attachments/assets/c91ff440-d630-4cf0-aa54-b6062b66dc05" />
