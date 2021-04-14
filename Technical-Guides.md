# Fedora 33 fix for azure ssh

Fedora 33 comes with crypo policy changes that azure does not like.

To get the old policy, use: ```sudo update-crypto-policies --set DEFAULT:FEDORA32``` and restart your PC

To get back to current policy: ```sudo update-crypto-policies --set DEFAULT```

Link to the solution: https://www.reddit.com/r/Fedora/comments/jh9iyi/f33_openssh_no_mutual_signature_algorithm/