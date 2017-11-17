go to home directory

Suspend:

    vboxmanage controlvm $(bosh int ~/workspace/deployments/vbox/state.json --path /current_vm_cid) savestate

Resume:

    vboxmanage startvm $(bosh int ~/workspace/deployments/vbox/state.json --path /current_vm_cid) --type headless