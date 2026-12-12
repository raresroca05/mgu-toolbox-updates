# Approved versions for MGU Toolbox and NBT Toolbox

This folder holds one signed list, `approved.json`, and the files it names in `files/`,
each under its own SHA-256 fingerprint. Every MGU Toolbox and NBT Toolbox from 0.7.1 on
reads the list when it starts, checks the signature with the key built into the app,
and puts in exactly the versions it names, each file checked against its fingerprint.

The list is written and signed with `node scripts/approved-list.js make` in the
toolbox's own folder. Never edit it by hand: one changed byte and every toolbox refuses it.
