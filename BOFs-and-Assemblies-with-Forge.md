# Forge
Forge is a command augmentation container that I highly recommend you use for extending Xenon's capabilities.
It includes support out of the box for:

* @Flangvik's [SharpCollection](https://github.com/Flangvik/SharpCollection)
* Sliver's [Armory](https://github.com/sliverarmory/armory)

To use forge with Xenon you just have to install the container:
```
sudo -E ./mythic-cli install github https://github.com/MythicAgents/forge.git
```

Then just "enable" the commands by checking the icon ✅ from within your callbacks!

```
forge_collections -collectionName SharpCollection

forge_collections -collectionName SliverArmory
```
<img alt="image" src="https://github.com/user-attachments/assets/6363977d-7856-4040-94d8-143be2aebda5" />


## .NET Tradecraft
For example, if you want to run `ADSearch.exe` inline (in current agent process):
```
forge_net_ADSearch -execution inline_assembly -args '--users --groups'
```
If you want to use fork n run instead of inline:
```
forge_net_ADSearch -execution execute_assembly -args '--users --groups'
```

OR You can always use the Xenon commands directly, but the .NET file must be available in Mythic already:
```
execute_assembly -Assembly ADSearch.exe -Arguments '--users --groups'
```

## BOF Tradecraft
Forge simplifies and standardizes BOF execution, because it enforces the proper data types each BOF requires. Plus you can use tab-complete for args.
```
forge_bof_sa-netshares -computername c0rnbread-dc01
```


