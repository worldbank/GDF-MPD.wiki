### Note on MPD Compute and Storage

Storage and processing capacity are key requirements that can be met either with hardware/servers installed at the site of operation or via off-site Cloud-based services. Factors that need to be taken into account include:

1) Quantity of data (so which types of CDR will be received, how many fields of each type are needed, what the retention rate will be over time etc.)
2) How much processing power is needed to aggregate the CDRs in the ways we might need and in the most timely manner.
3) How many people need access to the server to perform analysis, how often and what kind of workload this might put on the server.
4) How much memory the machine might need to perform all its functions, as well as deal with spikes in usage (eg. perhaps during emergencies)
5) Current cost of hardware, availability and technologies (these can change dramatically year on year)
6) Form factor (where the server will be housed and any limitations on power or space)
7) Budget constraints. (Project Managers need to balance three main factors: memory, CPU and storage space; and will usually need to prioritise storage space first, then memory, and then CPU)

An expert’s perspective: Flowminder’s Infrastructure Engineer
We asked Infrastructure Engineer Jake Jellinek to share some thoughts on how to spec out the hardware required for an MPD project:

“Flowminder has two servers that were specified over 2 years ago, so would not be identical today. However, they were 2U servers with multiple large disk drives in a RAID 6 configuration (In Ghana this gives 130TB of space, but again, this would be anticipated to be increased for any new server specified today). Processors, we would look again at availability and cost, probably choosing the fastest CPUs within budget constraints (usually below the highest available speeds, but not significantly) and maximising memory (the Ghana server has 512GB of ECC ram).

For processor, again in Ghana (the most recent server, but specced 2 years ago) we have four AMD EPYC 7413 24-Core Processors. Intel / AMD may change according to which is currently the best cost/performance choice, which is something that often changes.

In both the above cases, this is the specification of the "main app" server, however, there are other supporting systems needed, depending on the MNO, these can be virtual machines provided by the MNO or separate (probably 1U and much lower spec) hardware servers. The first supporting system would be a server (or Virtual server) that sits between the MNOs CDR database and our app server. It's function is to hash (ie. pseudo-anonymise) the CDR data before pushing it to our main app server. We would normally provide the code and hardware for this, but actually do not manage or have day to day access to this server in order to prevent our having unnecessary access to raw CDR data.

Other supporting servers or virtual servers may or may not be needed, depending on the MNO. These can function as a proxy server to allow limited access through to the main app server for remote analysts, or to provide authentication services for API access. These are optional and not used in the DRC, but are used in Ghana.

In summary, specifying server requirements involves a comprehensive analysis of several factors including data quantity, processing power, user access needs, memory requirements, hardware costs, form factor constraints, and budget limitations. The specifications for the servers in Ghana and DRC were determined based on these considerations and are detailed with examples of 2U servers with RAID 6 disk configurations and substantial memory and CPU resources. Supporting systems and servers are also included to ensure data processing and security, tailored to each MNO's setup and requirements.”
