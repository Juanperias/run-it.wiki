# What is a manifest?

Imagine the manifest as a list of instructions inside a toml which tell run-it what to do with the container and what programs to install, the goal of a manifest is to be simple yet powerful.

# Parts of a manifest
**pkgs**: <br>
      Type: List of strings <br>
      Summary: the list of packages which are to be installed in the container <br>
**distro**: <br>
   Type: String <br>
   Summary: the GNU/Linux distribution to be used for the container <br>
**container_name**: <br>
   Type: String <br>
   Summary: podman container name <br>
**default**: <br>
   Type: bool <br>
   Summary: If the indicated container will be used as default <br>
## Example of a manifest
this example is located in examples/ubuntu-manifest.toml
```toml
pkgs = ["neofetch"]
container_name = "my-ubuntu"
distro = "ubuntu"
default = true
```
 # How can i run a manifest?
running a manifest is extremely simple, just follow these steps
````bash
runit apply <manifest-path>
```
