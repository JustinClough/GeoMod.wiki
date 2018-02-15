Welcome to the GeoMod wiki!

Build and Installation instructions:

1. Clone or download this repository using the Github instructions on the home page.

1. Rename `config_template.sh` in the `aux` directory to `<your_name>_config.sh` .

1. Give yourself executing privileges: `chmod +x <your_name>_config.sh`

1. In `<your_name>_config.sh`, change 
`
GM_DIR=<Absolute_Path_To_Project_Root>
`
to the appropriate directory. For example, if you cloned this repository to `/foo/bar/baz/GeoMod`, 
then the change should look like
`
GM_DIR=/foo/bar/baz/GeoMod
`

1. Run the script to build and install GeoMod.
`
source <your_name>_config.sh
`

1. (optional) Feel good.