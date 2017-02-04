CTRL+SHIFT+u ubuntu qt-creator problem: http://superuser.com/a/670910



Make ubuntu sleep on power-buttin

    gsettings set org.gnome.settings-daemon.plugins.power button-power suspend

    gsettings set org.compiz.core:/org/compiz/profiles/unity/plugins/core/ hsize 5

    gsettings set org.compiz.core:/org/compiz/profiles/unity/plugins/core/ vsize 1

    gsettings set com.canonical.Unity.Launcher launcher-position Bottom


Uber haxor fix python lame indentation fuckup:

    :%s/^\s*/&&/g
