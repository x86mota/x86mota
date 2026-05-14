```bash
#!/bin/bash

function notice() {
	local main_repo='https://codeberg.org/x86mota'

	echo 'Despite maintaining this GitHub profile, my main space today is on Codeberg.'
	echo "URL: ${main_repo}"

    command -v xdg-open &> /dev/null && {
        xdg-open "${main_repo}" &> /dev/null
    }
}

notice
```