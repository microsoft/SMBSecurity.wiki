# Server Message Block

## SMB

Server Message Block (SMB) is a network file system protocol. It converts file system calls and data into network packets, which are passed between two computers. This allows one computer, called the file server or SMB server, to share files with other computers on the network or a connected network.

## Dialects and versions

SMB has a number of dialects. Each dialect is a variation of the SMB protocol; adding things like security updates, new feature, performance optimizations and so on. 

Various dialects have been grouped together into a version of SMB. This is done to simplify discussing and marketing SMB.

# SMB Server vs SMB Client

It's best to ignore the operating system name when thinking about SMB server and SMB client. The same device can be both SMB server and SMB client at the same time.

## SMB Server

The SMB Server is always the device hosting the file system. This is the device where the network share is created and the physical storage is attached, either directly or remotely via something like a SAN.

This can cause confusion with Windows OS naming, because Windows 10/11, which are Windows clients, can also be an SMB server if you share a folder. Likewise, Windows Server can be an SMB Client.

In Windows this is called the Server service. The registry/official name is LanmanServer, which comes from Windows old SMB1 roots. Lanman was one of the original SMB protocol dialect names.

## SMB Client

This is the device accessing the remote file system. Or, the system which maps the network drive.

In Windows this is called the Workstation service. The registry/official name is LanmanWorkstation, again coming from Windows old SMB1 roots.


# SMB v1, v2, v3

## SMB1

SMB1 is a term used for the original dialects of SMB. This is a group of all the pre-MS-SMB2 dialects.

Microsoft has [deprecated SMBv1](https://aka.ms/StopUsingSmb1) and is in the process of [removing it from Windows](https://techcommunity.microsoft.com/t5/storage-at-microsoft/smb1-now-disabled-by-default-for-windows-11-home-insiders-builds/ba-p/3289473). The short version of why has to do with security. SMBv1 is about 40 years old and hasn't been updated in over 25 years (as of 2022). It is a big gaping security hole on networks, as [WannaCry](https://en.wikipedia.org/wiki/WannaCry_ransomware_attack) and its variants showed. Plus, SMB1 is all plain text, which cannot be used on secured networks.

## SMB2

SMB2 is based on an open protocol specification maintained by Microsoft called [MS-SMB2](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/5606ad47-5ee0-437a-817e-70c366052962).

SMB2 introduced a number of network and performance optimizations, plus a number of security updates. SMB2 was a rewrite of SMB1 for modern networks and broadband Internet. Though the basic premise of how SMB1 works is shared in SMB2.

## SMB3

SMB3 and its dialects belongs to the MS-SMB2 protocol specification family. The current version, SMB 3.1.1, was designed to be modified in a way that new dialects would not be needed for quite some time.

On a historical note: There was a large change to MS-SMB2 after SMB2 dialect 2.1 was released, adding a number of data center features. SMB 3.0 was originally called SMB 2.2, and you can still see SMB 2.2 referenced in some old documents online. Microsoft marketing decided it should be named SMB3 to denote a major update to the protocol.

# Common Implementations of SMB

There are three common implementations of the SMB protocol in operating systems: SMB, Samba, and CIFS.

## SMB

This is the official Microsoft name for the Windows implementation of the SMB protocol.

## Samba

[Samba](https://www.samba.org/), or Samba Server, is the Linux/Unix/FreeBSD (Linux) implementation of SMB. It is included with most major Linux distributions.

## CIFS

CIFS, or Common Internet File System, was the last SMB1 dialect. It was also a cross-platform name for the SMB protocol used by Microsoft and its partners to compete with other network file systems during the mid- to late-1990s.

The 'C' in CIFS is commonly pronounced with a 'S' sound. Pronounced /ˈsɪfs/ in the English phonetic alphabet.

## SMB vs Samba vs CIFS

It is common for companies and people to use SMB, Samba, and CIFS interchangeably when discussing file sharing using the SMB protocol. 

Microsoft, and in turn Microsoft documentation, will use the term SMB when referring to file sharing with the SMB protocol.

The Linux community will mostly use Samba when discussing file sharing with SMB. Though CIFS is used by some.

CIFS is most commonly used by NAS manufactures when referring to file sharing over SMB.

There's no wrong term, and the best one to use depends mainly on the audience. The important part to know as an IT professional is that they all refer to different implementations of SMB in Windows (SMB), Linux (Samba), and NAS (CIFS) devices.
