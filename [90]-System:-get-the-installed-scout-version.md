Here is a small script to know if scout is installed on a Mac from [Thijs Xhaflaire](https://github.com/txhaflaire/). It can be useful to report this information to a MDM server for example.

Previous to 2.0.0
```bash
#!/bin/zsh
###
#
#            Name:  Scout - version.sh
#     Description:  Reports version of Scout binary if installed.
#         Created:  Sat Mar 28 2020
#   Last Modified:  20XX-XX-XX
#         Version:  1.0
#
#
# Copyright Thijs Xhaflaire - bol.com bv.
#
###
BINARY="/usr/local/bin/scout"
if [[ -f "${BINARY}" ]]; then
	VERSION=$("${BINARY}" version | awk 'NR==1{print $1}' 2>/dev/null)
	/bin/echo "<result>${VERSION}</result>" 
else
	/bin/echo "<result>Not Installed</result>"
fi
exit
```

2.0.0 alpha 01 or later
```bash
#!/bin/zsh
###
#
#            Name:  Scout - version.sh
#     Description:  Reports version of Scout binary if installed.
#         Created:  Sat Mar 28 2020
#   Last Modified:  20XX-XX-XX
#         Version:  1.0
#
#
# Copyright Thijs Xhaflaire - bol.com bv.
#
###
BINARY="/usr/local/bin/scout"
if [[ -f "${BINARY}" ]]; then
	VERSION=$("${BINARY}" --version | awk 'NR==1{print $1}' 2>/dev/null)
	/bin/echo "<result>${VERSION}</result>" 
else
	/bin/echo "<result>Not Installed</result>"
fi
exit
```