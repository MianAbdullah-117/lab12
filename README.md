# lab12
Summary of the Practical In this lab I created solution.py in ~/blockchain-labs/lab12 on Kali Linux. The unsafe ledger accepted the same Alice-to-Bob transfer of 40 twice, leaving Alice with 20 and Bob with 80. The safer ledger stores a next nonce for each sender: the first transfer with nonce 0 succeeded and the repeated one was rejected with 'nonce rejected', leaving Alice 60 and Bob 40. For the extension, a transfer from Alice to the unknown account Mallory was rejected with 'unknown account rejected', and the balances stayed at Alice 60 and Bob 40. The program printed PASS.

Viva Questions and Answers

Q1. What is a replay attack? Answer: A replay attack re-sends a valid message or transaction that was already accepted, so the action happens again, for example paying twice.

Q2. Why did the unsafe ledger lose money? Answer: It had no way to know the second instruction was a copy. It processed both transfers of 40, so Alice dropped from 100 to 20.

Q3. How does the nonce stop the replay? Answer: The ledger stores the next expected nonce for each sender. After nonce 0 is used, next_nonce becomes 1, so a second transfer with nonce 0 is rejected.

Q4. What was the required extension? Answer: Before any other check, the safer transfer now confirms that both sender and recipient exist in the balances. A transfer to Mallory, who has no account, raises 'unknown account rejected'.

Q5. Why must a rejected transaction not change state? Answer: If part of a failed transaction were applied, balances could become wrong. A transaction must be all-or-nothing (atomic), so after the Mallory rejection balances were still 60 and 40.

Q6. Why check accounts before the nonce? Answer: The code looks up balances and nonces by account name. Checking existence first avoids errors and gives a clear rejection reason.

Q7. How do real blockchains prevent replay? Answer: They combine per-account nonces, digital signatures and chain IDs. Ethereum's EIP-155 puts the chain ID in the signature so a transaction from one network cannot be replayed on another.

Q8. Is a nonce alone enough for security? Answer: No. Without signatures, an attacker could create a new transaction with the next nonce. Signatures prove the sender approved each transaction.

Q9. Write a short threat model for this lab. Answer: Attacker: anyone who can resend or change a payment request. Asset: account balances. Weakness: no nonce and no recipient check. Mitigation: sender nonce, recipient validation, signatures and atomic state changes.

Q10. What is the difference between this lab's nonce and the Lab 05 nonce? Answer: In Lab 05 the nonce is a number miners change to find a valid hash. Here it is a sequence number for an account's transactions to stop replays.

Q11. What does the LIMITATION line mean? Answer: Real security also needs signatures, chain IDs, careful validation and operational controls; a nonce in a toy ledger is only one part.

Q12. Why test with a negative case like Mallory? Answer: A negative test proves that invalid input is actually rejected without side effects, not just that valid transfers work.

Conclusion The practical showed how a ledger without replay protection lets one instruction be applied twice, and how a per-sender nonce prevents it. The extension added unknown-account rejection and confirmed that rejected transactions do not change balances.
