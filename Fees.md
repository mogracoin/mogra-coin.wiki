## The transaction fee is calculated in the same way as for smart accounts: for each time the script is called, total transaction’s fee increases by 0.004 WAVES.

Examples:

*  If user will transfer MOGRA from scripted account the final fee is 0.009.waves
*  x for a TransferTransaction of a MOGRA from a Smart Account would be 0.001+0.004+0.004=0.009 WAVES
Note. If a scripted account transfers a smart asset, then the fee is increased twice (the fee increases +0.004 every time the transaction is validated by account’s script or asset’s script).

Starting from node version 1.3.1, after activation of feature #16 “Ride V5, dApp-to-dApp invocations”:

* For Invoke Script transactions, canceled the extra fee of 0.004 WAVES for smart assets in payments and script actions.
* For all types of transactions, the extra fee of 0.004 WAVES for sending a transaction from a smart account or dApp is only required if the complexity of sender's account script or dApp script verifier function exceeds the sender complexity threshold.

Versions 1.3.x are currently available for Stagenet only.