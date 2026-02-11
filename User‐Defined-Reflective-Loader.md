# User-Defined Reflective Loader
Hopefully you know what a UDRL is, but if not go and read about them first [here](https://www.cobaltstrike.com/product/features/user-defined-reflective-loader).

Xenon has 3 output formats for the agent:
* Exe
* Dll
* Shellcode

The shellcode output format is often used because it allows the operator more flexibility to execute the agent in an evasive manner.

## Shellcode Output Format
The shellcode output for Xenon is produced using Raphael Mudge's [Crystal Palace](https://tradecraftgarden.org/) linker with a Xenon DLL to produce Position Independent Code (PIC). The Xenon container has the Crystal Palace linker locally and performs linking during the build process.
1. Operator generates Xenon (shellcode format)
2. Xenon DLL is generated
3. Crystal Palace linker bootstraps a reflective loader to the DLL to make it PIC
4. Operator downloads bin file

## Reflective Loader Customization
By default, Xenon shellcode will use a basic reflective loader that can be found under `Xenon/Payload_Type/xenon/xenon/agent_code/Loader/default`. The reflective loader piece of an agent is often a prime target for building detection, such as cobalt strike's default reflective loader which is heavily signatured.

To customize the reflective loader you can of course modify the code of the default directly, or you can upload the files for your loader during the payload generation process.

> [!IMPORTANT]
> Custom RDL must include all needed source files or libraries in a zip file.

```bash
# Clone basic loader
git clone https://github.com/nickswink/crystal-simple-loader.git

cd crystal-simple-loader

<< Make your changes >>

# Zip everything 
zip -r loader.zip .

# Upload loader.zip during Xenon build process
```
<img width="1303" height="638" alt="image" src="https://github.com/user-attachments/assets/eb05bce2-2c2f-4f3a-a62d-d9ad5ba3ae07" />


