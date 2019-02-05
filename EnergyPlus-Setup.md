OpenStudio-2.7.0 comes with EnergyPlus-9.0.1 pre-installed, however, it does not enable you to run E+ CLI.  You need to download and install energy plus separately.  There are then basically two main things you need to do after installing EnergyPlus to be able to run the EnergyPlus CLI. (replace everything in brackets with numbers, letters, etc).


1. Add `energyplus` and `ReadVarsESO` (else, `runreadvars` cmd will not work):
- `sudo nano /etc/paths`
- Add `/Applications/EnergyPlus-[version]`
- Add `/Applications/EnergyPlus-[version]/PostProcess`

2. Add ENERGYPLUS_DIR environment variable:
- `sudo nano ~/.bash_profile`
- Add `export ENERGYPLUS_DIR=/Applications/EnergyPlus-[version]` to file

