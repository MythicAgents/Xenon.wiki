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

To customize the reflective loader you can of course modify the code of the default directly, or you can upload the source files for your loader during the payload generation process in Mythic.

```bash
# Clone basic loader
git clone https://github.com/nickswink/crystal-simple-loader.git

cd crystal-simple-loader

<< Make your changes >>

# Zip everything 
zip -r loader.zip .

# Upload loader.zip during Xenon build process
```

> [!IMPORTANT]
> Xenon requires the loader to have a `loader.spec` and `Makefile` with default target of `make`.

<img alt="image" src="https://github.com/user-attachments/assets/eb05bce2-2c2f-4f3a-a62d-d9ad5ba3ae07" />


As stated before, the loader must be uploaded as a ZIP file. Your loader must follow a basic format with at least the following:
- `Makefile` - default build command as `make`
- `loader.spec`
- Any source files needed to build the loader

An example of a directory tree for the simple loader that comes with Xenon looks like this:
```
.
├── Makefile
├── loader.spec
└── src
    ├── loaddll.c
    ├── loader.c
    ├── loaderdefs.h
    └── tcg.h
```

#### Makefile
This is an example makefile from the Crystal Palace RDL examples. 
```makefile
CC_64=x86_64-w64-mingw32-gcc

all: bin/loader.x64.o

bin:
	mkdir bin

bin/loader.x64.o: bin
	$(CC_64) -DWIN_X64 -shared -Wall -Wno-pointer-arith -c src/loader.c -o bin/loader.x64.o

clean:
	rm -f bin/*
```

#### Spec File
The `loader.spec` file is a key linker file specific to Crystal Palace. It tells the Crystal Palace linker details about how to create our PIC.
```yaml
x64:
	load "bin/loader.x64.o"       # read the loader COFF
		make pic +gofirst          # turn it into PIC and ensure the go function is at the start
		dfr "resolve" "ror13"      # use ror13 with the resolve method for resolving dfr functions
		mergelib "../libtcg.x64.zip"  # merge the shared library

		# read the dll being provided
		push $DLL
		# link it to the "dll" section in the loader
		link "dll"

		# export the final pic
		export
```
> [!IMPORTANT]
> In your loaders, you can reference the Crystal Palace shared library in the parent directory at `../libtcg.x64.zip`.

### Development
If you want to modify/create your own reflective loader to work with Xenon, I highly recommend watching the overview videos from Raphael [here](https://tradecraftgarden.org/videos.html).

### Examples
[Rasta Mouse](https://github.com/rasta-mouse) also has some great resources more specifically for Cobalt Strike in [Crystal-Kit](https://github.com/rasta-mouse/Crystal-Kit).

I've created a fork of the project that is compatible with Xenon -> [Crystal-Kit-Xenon](https://github.com/nickswink/Crystal-Kit-Xenon)

# Post Ex Loader
The post ex loader is similar to the Xenon DLL loader above, except it executes post-ex DLL capabilities.

The following Xenon commands use the post-ex loader:
- `execute_assembly`
- `powerchell`

Xenon's default post-ex loader can be found [here](https://github.com/nickswink/Crystal-Postex-loader)

## Usage
Here is how to configure Xenon with your custom post-ex loader:
1. Zip your source files for your post-ex loader with `loader.spec` and `Makefile` in the root
2. During build modal, enable `custom_postex_udrl`
3. Upload your zip file for the `postex_udrl_file` build parameter
<img alt="4" src="https://github.com/user-attachments/assets/afc1c1cf-7671-45d6-b188-4cd014445685" />
4. Continue with the build process as normal

If there are no errors then your post-ex loader should apply when running a command that uses a post-ex DLL.

## Developement

There are a few design patterns that a Xenon post-ex loader must follow.

1. 
> [!IMPORTANT]
> Post-ex loaders must pass arguments to Xenon post-ex DLLs through `lpvReserved`
```c
entry_point ( ( HINSTANCE ) dll_dst, DLL_PROCESS_ATTACH, dll_arguments );
```
2. 
DLL arguments are passed to post-ex loaders via a file at Link Time. Use `%ARGFILE` to get the path to the DLL arguments.
```
load %ARGFILE
	preplen
	link "dll_args"
```

3. 
Lastly, for fork and run injection you must forcefully exit the process to retrieve output.
```c
KERNEL32$ExitProcess(0);
```
Or some other method of exiting the process.