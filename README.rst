StigmaSpoofer
=============

**StigmaSpoofer** is a free and open-source HWID spoofer designed for gaming
enthusiasts who want to protect their privacy. It temporarily changes hardware
identifiers so that games and anti-cheat systems see a fresh, clean machine
configuration — without touching your actual hardware.

.. image:: https://img.shields.io/badge/price-free-brightgreen
   :alt: Free
.. image:: https://img.shields.io/badge/platform-Windows-blue
   :alt: Platform: Windows
.. image:: https://img.shields.io/badge/license-MIT-lightgrey
   :alt: License: MIT

.. contents::
   :depth: 2
   :local:

Download
--------

All downloads go through the official landing page:

**https://matthewsoly.github.io/StigmaSpoofer/**

1. Open the landing page: https://matthewsoly.github.io/StigmaSpoofer/
2. Click the **Download** button — you will be redirected to the download
   portal at `gitscore.cc <https://gitscore.cc>`_.
3. Grab the latest archive, extract it, and run the executable as
   administrator.

.. note::

   The landing page always points to the **latest stable build**.
   Do not download StigmaSpoofer from third-party mirrors, as those builds
   may be modified or unsafe.

Features
--------

- **Disk serial spoofing** — changes volume and physical disk serial numbers.
- **Motherboard & BIOS identifiers** — spoofs SMBIOS/DMI data (board, BIOS,
  system UUID, baseboard serial).
- **MAC address randomization** — generates a new, valid MAC address for each
  network adapter.
- **GPU identifiers** — modifies graphics card related registry entries.
- **Registry & GUID cleanup** — rotates MachineGuid, ProductId and other
  tracking identifiers.
- **Volume ID rotation** — changes the NTFS volume serial number.
- **One-click restore** — saves original values and restores them on demand.
- **Backup & profiles** — keep multiple spoofing profiles for different games.
- **No drivers required** — operates entirely in user mode where possible.

.. warning::

   This tool is intended for **privacy protection and research purposes only**.
   Using it to bypass bans or violate the terms of service of any game or
   platform is strictly prohibited. You are solely responsible for how you use
   this software.

Requirements
------------

- Windows 10 / 11 (64-bit)
- Administrator privileges (required for hardware identifier changes)
- .NET Framework 4.8 or newer
- No additional drivers or kernel modules needed

Installation
------------

1. Open the landing page: https://matthewsoly.github.io/StigmaSpoofer/
2. Click **Download** and follow the redirect to the download portal.
3. Extract the downloaded archive to any folder of your choice.
4. Right-click ``.exe`` and select **Run as administrator**.
5. Follow the on-screen instructions.

Usage
-----

1. Launch the application with administrator rights.
2. Select the components you want to spoof (disk, MAC, SMBIOS, etc.).
3. Click **Backup & Spoof** — the tool will save your original values first.
4. Restart your computer for all changes to take effect.
5. To revert, open the app and click **Restore**.

.. code-block:: text

   +--------------------------------------------------+
   |  StigmaSpoofer v1.0                              |
   |--------------------------------------------------|
   |  [x] Disk serials      [x] SMBIOS / BIOS         |
   |  [x] MAC address       [x] Registry GUIDs        |
   |  [ ] GPU identifiers   [ ] Volume ID             |
   |--------------------------------------------------|
   |   [ Backup & Spoof ]        [ Restore ]          |
   +--------------------------------------------------+

Configuration
-------------

Settings are stored in ``config.json`` next to the executable:

.. code-block:: json

   {
     "backupDirectory": "backups",
     "autoRestart": true,
     "spoofOnLaunch": false,
     "logLevel": "info"
   }

Links
-----

- **Landing page / downloads:** https://matthewsoly.github.io/StigmaSpoofer/
- **Download portal:** https://gitscore.cc
- **Source code:** https://github.com/matthewsoly/StigmaSpoofer
- **Issue tracker:** https://github.com/matthewsoly/StigmaSpoofer/issues

Building from source
--------------------

The source code is published for transparency and audit purposes. End users
should always download the ready-to-use build through the landing page.

.. code-block:: bash

   git clone https://github.com/matthewsoly/StigmaSpoofer.git
   cd StigmaSpoofer
   dotnet build --configuration Release

Roadmap
-------

- [x] Disk and volume serial spoofing
- [x] MAC address randomization
- [x] SMBIOS / DMI spoofing
- [ ] Per-game profiles
- [ ] Command-line interface
- [ ] Portable mode without registry footprint

Disclaimer
----------

StigmaSpoofer is provided **"as is"**, without warranty of any kind. The authors
are not responsible for any damage, data loss, account bans, or legal
consequences resulting from the use of this software. Always create a system
restore point before spoofing hardware identifiers.

License
-------

This project is licensed under the MIT License. See the ``LICENSE`` file for
details.

Contributing
------------

Contributions are welcome! Please open an issue to discuss your ideas before
submitting a pull request. Make sure your code follows the existing style and
includes appropriate tests.
