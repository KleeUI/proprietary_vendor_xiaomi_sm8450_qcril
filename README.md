# Xiaomi SM8450 QCRIL migrations

This repository contains the unmodified QCRIL database migration inputs
extracted from the Xiaomi 12 (`cupid`) stock vendor image. They are proprietary
device data, not original KleeUI source code, and remain subject to the rights
of their respective owners.

KleeUI keeps its deterministic database builder and compatibility defaults in
`device/xiaomi/cupid/qcril-database`. Separating the stock inputs here prevents
generated `vendor/xiaomi/sm8450-common/Android.bp` files from carrying local,
unversioned build changes.
