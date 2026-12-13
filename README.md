# lab-vms

FLARE-VM (Windows 10) and REMnux (Ubuntu) malware-analysis lab VMs, in their original clean state as imported.

Download every part from the [v1 release](https://github.com/revtiai/lab-vms/releases/tag/v1). Each VM is a password-protected 7-Zip archive (AES-256, file names hidden) split into parts under 2 GiB. You need the archive password.

1. Put all the parts for one VM (for example every `FLARE-VM.7z.0NN` file) in one folder.
2. Open the `.001` file with 7-Zip (Windows), Keka (Mac) or `7zz x` / `7z x` (Linux), and enter the password. The parts are joined automatically.
3. **FLARE-VM**: open `FLARE-VM/Flare-VM.vmx` in VMware Workstation, Player or Fusion. Choose "I copied it" if asked.
   **REMnux**: import `Remnux.ova` (VMware: File > Open).

Both VMs start on the same isolated LAN segment. Follow the lab sheet for the network set-up and take your own clean snapshot before you start.

Allow about 100 GB of free space: the downloaded parts plus the extracted VMs. `SHA256SUMS` lists a hash for every part.

FLARE-VM contains the coursework samples inside password-protected archives. Open them only inside the isolated VM.
