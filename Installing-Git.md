Since Git installation on Linux and MacOS is pretty straightforward, this guide will focus more on Windows installation. We want to get some of the setup scripts for this repo working, and that requires specific configurations. Mostly because the writer of this Wiki doesn't know how Windows work. Unfortunately.

Choose one of the followings based on your Operating Systems:
- [Installation on Linux](#installation-on-linux)
- [Installation on MacOS](#installation-on-macos)
- [Installation on Windows](#installation-on-windows)

*For more details, visit the official documentation website:* https://git-scm.com/book/en/v2/Getting-Started-Installing-Git.


## Installation on Linux

For Fedora or any closely-related RPM-based distribution:
```
sudo dnf install git-all
```
For Debian-based distribution:
```
sudo apt install git-all
```


## Installation on MacOS

Run the following command on your Terminal:
```
git --version
```
If you don't already have Git, the command will then prompt you to install it.


## Installation on Windows

Visit http://git-scm.com/download/win and the download will automatically start.

When you run the installer, there are the options to choose so that our scripts will be compatible to the new environment. Here are some basic steps when running the installer. **Note: I'm running an installer for 64 bit version on Windows 7**.

- Read the terms and conditions: pls do.
- Select installation folder: Click "Next" unless you know what you're doing.
- Select components to install: You can choose more components if you want.
![git-components](https://lh3.googleusercontent.com/XrW4q7UP5jJnZzf8VGBhfF4qWiDcsEWC_VzuRWRJ76FhoPAtX2buJT2H4G-5CUVF_yaYNTvIspRtAur2ddA5tCcN79y2-yye5ODVLYg_WAFw8-FHT5EBZ5zU8GbuZm1iG9ixR1405re9BX84Z8gxX639zR9byuhoRYKQbYGTEi630FgQQadrSGdEOoSY_ifqNZPee9ioSabUSnaZaejALALxgUBVPt0Vku73GiCIxMX-OSNN9RTlLbAJl540TI6RXlZxHWJC4ZfB5DMfEPV9zrNwVpiUMo0BwkWFLfc3jnEgZnPTajnfIdoqUG7MFSP5jcPTdSWOJOAMBTd49DcSvhQjG0wsM5X71vEmVBPOIs84F-5xt_wCqaGHgL6XwXjbrRwm55CsoZLQkwaJVzzSs6J-sFyWOWZOMVXQT0Wxl-XREAzUvjIExD2X3pUxm7DIRMOgTQGeZLZcUvTx9bt5LGjT6d-Cqv4JtHW0FDJgjZxKEFu3qXVv6yEPWYn13gJCVGWMPkaNv8WfO9LEdH8oKRALxAA119hOGRgr5ffBHcq-rj2OVsTFid9rK-D_07g7Nf6s1ZOEdYq36uI7ZB-kv0vTGpYc-p939IgY9KIfOLHvdRDuTLzcPNuOYpOctVpH8YhDpXnG_ApjTfyVvQTGV3rDm1eKYTYeuSDXuwxk1QUFTBT6kKXjrvN_Htl2bWLZrUfiqW2bW5s0ZOb9fw=w513-h400-no)
- Select start menu folder: Click "Next", or "Don't create a start menu folder".
- Choosing the default editor used by Git: If you have never used a command line text editor before, choose Notepad++ or VS Code. Otherwise you can use Nano or Vim, whichever you prefer. However, I would recommend using the command line, since it's not that complicated anyway.
- Adjusting your PATH environment: This is crucial and may affect your use of cmd.exe in the future. If you don't want Git to interfere with your cmd. You can choose the second option, but you will need to do some tasks manually when setting up the repo later.
![git-path](https://lh3.googleusercontent.com/1JYcVrETQTuM40y3DBrUJ1qUZT0QQc95sGdOnD7pUSdSWo_m1rBtb6ckpN0NyoHaAwSDRkZz5fPH7GQqwaqqlgF5kPiAO88XOhJNBWT6WhWd_H4SJijhvUHdzNOfb79APbDQj2zYXw0Jmba05_8pZPqB-LntXfiJnmYTEDU6CgavwTMY9yzeZv4F67wulY8_p_1yeQM06M882JZHkh1VJmUgiQHUG23AaZdsC6dKwslaOWwekdzPLrns6XctNZ242mjlt_eESdsH1bJytoihGF_7FM6vQP3CCjgutbC_Dd2Peb0YZkMBp-oYAEZO5yJ9J-JIdez1j3BfpVmybGfUWBCzmBZGovWeC6M2LiZmcoyiHnKng5CRPAaSLYShZ7syEA2ERw34TcBFgIbwUZ2sSb6xYauxMiwM8Cpvy_OMPnuCn11QkZuSewTmg-9GHoLEkUQjajMC4HNsNP2UhEvTTedYosQDJI6ezuUXSxqsygaZoPC_sWmtca3daBjEyU2vgHPTS4tHeHLu_5QJJaYpcUF6ovtaeFMKUgd6tH0FnjUFwMI3kdpPT-m0sOMBFr5DSV5r2KOo-ZmuS2GlTIzIRO8EnyuerRDlvCghWn_vTZHJ43C3lXvcn1zQJU_qAGFnkidFzUr0fznLLH9bK9RCbJNpecaiR_RPcTRPn8oN7OU4QLce8tJm2mtHyr1kvPIkjMS5cmEtRS1OdyGCWA=w512-h397-no)
- Choosing the SSH executable: Use OpenSSH.
- Choosing HTTPS transport backend: Use the OpenSSL library.
- Configuring the line ending conversions: Checkout Windows-style, commit Unix-style line endings.
- Configuring the terminal emulator to use with Git Bash: Use Windows' default console window.
![git-terminal](https://lh3.googleusercontent.com/jv1W_993SkXedA8PTFQpFHIfBN26MIUGiworQfsAQS2ZVOZeJk_J_pOdwn5ZRsUXa89LnH85LIH7C9K5EkBFFzMNJxarwXzP8f0Rq5BnU987NaMm2zlT704U1nN9_mqMt69giju7yZHvqg0BkpPEzP6HJ8XlNX0n0KCPTGfEYPN8kLfiXlCBvanw9T5nQDaSLa2VPV_-1Y9tvUG7xKdWs9SS8-DuwdNHqZstw1Pzd90U7lsJS6_YxLeYfsbAW0eHUM4RGeg1gmnN-BSgD9rxYJHEChRXaMQO2rAcVY8pB6SK_H1qM2ru0zr838YdkBW1hUbAXCVbY0cxYwgvEGh-LwUp-FC0EQ5dqwIJra7VSm8qb6og3o31VxJip7dTdmyImH2lhHs5DWAQlNlQa1rX4CUza9gBgSRJgAuLf17JtIUwlek0l18QKBDjghSLZDFdoaDOajb677bSqu5G4ivSmQG9DkUQkgeYxldzxZ52PhLPgSzlzgSyxCaMAxLW8cvvUa8fO-FHZrMLbVi9Ms4rLK_6rNsWtKJINgUG67c7pzZYEEz83jW5LBZvqZ5HBoifhX0HlngV8Aj-27F8IvLR2gkgyfuzqEq30ghYHbDB-6wDb1NyfZDdLNM9TkFQbPSRwWbTeU9pwu4wjSTHWMEN6TYLrbsqqhyzoZkvqm2WMaGfoQDmDRw8daOdHMSzMqkYsWT9ofUyIdUZ1pLGPA=w510-h400-no)
- Configuring extra options: You can decide which features to enable at this step.
![git-extras](https://lh3.googleusercontent.com/yttINRacaHCr6Qvn-XkOeakK0MYn6mHlVJsFskZMYw1LEWmWseC0Qr8i4at1rw367vbOuFBhiMTjrSrFaTSbK7sJUMj1I6tIvSIIe8N0_yoKSVZMGo05p9cu7ix7OQV0AnCVeDgZqqxK-KWVWGWHT4CVHcAOUGKKxAg2XzXULm5qQDTPY9R4bxlv3TOUGhpgAtt4RCRif3iXFZuCODSXBRr9ptRMJFAY0Rx4bF7k2CpKC_hopTkrjZZxdmZ5qDql6xL5MIcxM_osvbVA37WWnR_3o8ywj4G7DnfzrGM4P8_oxe8Wz6LEw8zsIGGFqWGCCBJUIJ12LKPR72mJMGDh85r0NIDsykdbCqx7cRnrYMIbZMu4UHMATZNwEraXQWmU2o3Uu4LsYBGcAk1Tx5zGBGVtcdUzBh933XhynvEZI63PfiRsksqdvjc3Cf5BHKPODp-jZQicpCd3oJy8nXo0Q41rCi2wX-QvkfbxdhueCnW27Eh8bkoq33uaUOUGVnbeRnkkWiPvRgMVVmLg3WNKGbesQsHiQrofTf6MtYhYMTZpN5ucL6mwcLdzTF3lSQ69qSFQoW7VKxFGfoDPjwNH-bgiyZnL8kf1_ikJ-lAKCck0QiA_Xg7Wr2ygb5tvBGusgCHC5qp2w6vbCptQ3w8Pqn35MY-9eHJYABQHESGcBekBVr3H-PVurzcDEMqKieCp_byuyf0T3TSpzcbOFg=w511-h395-no)
- Install
- ???
- Profit


To verify that Git has been installed successfully, open Terminal/Command Prompt and type `git --version`. If there's no error when you run that command, it means Git is ready to use.