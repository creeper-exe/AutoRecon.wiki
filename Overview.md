# Welcome to the AutoRecon Documentation

## What is AutoRecon

AutoRecon is a multi-threaded network reconnaissance tool that performs automated enumeration of services. That was developed by 

## Who is it for?

It is a time-saving tool for use in CTFs and other penetration testing environments (e.g. OSCP). It may also be useful in real-world engagements.

## How does it work?

The tool works by firstly performing port scans/service detection scans. From those initial results, the tool will launch further enumeration scans of those services using a number of different tools. For example, if HTTP is found, nikto will be launched (as well as many others).

Everything in the tool is highly configurable. The default configuration performs no automated exploitation to keep the tool in line with OSCP exam rules. 

**CAUTION ⚠**

If you wish to add automatic exploit tools to the configuration, you do so at your own RISK. The author will not be held responsible for negative actions that result from the MIS-USE of this tool.

