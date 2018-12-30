Welcome to the bq76-BMS wiki!  

This page will capture short and long term goals of existing and future product roadmap. There will be enough detail to help form LOE of development, testing, and any manufacturing impacts. The idea for this information is to best depict the time spent on current vs. NG (next gen from here on) investment.

# Existing BQ76 Solution
Todays solution has seen iterative improvements for nearly (2) years. It's base BQ76 driver has seen very little need for improvement, but managing peripherals of all the external components to it is where the iterations have taken place. These include:
* Power Management. A complete redesign of the PIB (power interface board) was done early 2018, and reduced running and quiescent power reduction nearly 15x it's original design. This has proven significant shelf life extension, and lower run time cost
* SSR / MOSFET management improvements. These were targetted on reliable start and stopping of LOAD and CHARGE gates
* Business Rules. A very complex set of business rules exist, and protect the BMS from OC, OV, UV, UT, OT, SOC, TTL, and more. A very detailed poster sized rules engine chart was created, and maintained.
* Cell Balancing. Applying many/all instruction given from NEC and Nissan team, were implemented, and now show significant improvements in maintaining very accurate cell balancing on latest version
* Sleep Mode. Great effort was invested in measuring running and quiescent power consumption, and flushed out all current value, but also last remaining improvement that can be made.
 
# Proposed Upgrade Features on BQ76  
With the stable state of todays version of the Cinetrix product, there was a lot of knowledge obtained, and designs that were never put into the existing production product. That stated, the existing BQ76 BMS chip is now more than 6yrs old, and improvements in IC's continue, allowing other exciting options in ability to make a higher performance, integrated features, and lower cost to be considered on remaining in the competitive battery space. There will be a summary at the end of this wiki to identify highlights.

The last improvement to conquer for the BQ76 Driver would be putting it into the lowest sleep mode allowed by the design. Todays driver is optimized for the production product with a (2) chip BQ76 design. However, we have designed and built 1, 2, 3, and 4 chip boards all showing compliance with existing driver. The tests performed during the redesign of the PIB showed that there is a hardware bug on the main host IC. All the slave IC's can be put into deep sleep mode, as can the host. However, unlike all the slave IC's that can be 'woke up' from deep sleep, the host IC cannot. It was identified as one of the pins being held low, and can be corrected with a new board refactor. 

## Details
Proposal will state a new TI Eval kit is obtained with reference design of the hardware. The proper pin assignments during the differential chaining of each IC will call out the proper design blueprint, and will be updated on the BQ76 BMS. The driver can also be verified on the eval board before code changes rollout to production units.  
An extraneous test process and very low power measurement will be taken before next version release.

# Connected Battery  
The entire point of designing the BQ76 BMS was to have network connectivity at it's foundation. The first versions incorporated a fully operational Zigbee 2 compliant coprocessor chip. This board is still operational and available to leverage the 802.15.4 radio protocol. It has demo code proven to sustain network updates of all energy cell readings, current, and more. 

Changes in the networking fabric have been working at exponential improvements, and options far better than 802.15.4 exist today, with higher speed transfers, lower power, industry standardization, and interoperability. Perhaps the most important feature today is lack of a Gateway device to interact direct with IP based systems. This allows an 802.11.x network to directly interact with the proposed WiFi mesh most desired.

Proposal will state a rewrite of the existing atmel based driver to a Tensilica Xtensa Dual Core WiFi/BLE processor has enormous value, firmware stack, and price value (@ < $3 per SOM). This will allow Bluetooth diagnostic, configuration, and WiFi connectivity simultaneous on all battery data, and control. These network options range from BLE broadcast (soon unicast) mesh, beaconing, and central/peripheral config, to 802.11.x star/mesh hybrids.

Once the BMS driver has a rewrite on this new 32bit dual core, we can enable the wireless control of the battery from an onsite mesh, to a global cloud reachability. 

# Chemical Upgrade
The best possible advantage of producing hundreds of Power Packs for the demanding Entertainment Industry was the customer and user feedback of the community. The #1, #2, #3 items ranked from multiple years of deployment, sales, rentals use were (not in priority order)
* Smaller Size
* Lighter Weight
* Simpler User Interface  

By migrating away from Todays LiFePO4 to a more modern NCM cell technology provides all these feature upgrades at a lower price !! The ability for the manufacturing to continue to optimize, and stability of the Lithium industry supply channels to form, has allowed vendor relationships and contacts to be established. 

Proposal will state the samples obtained, and prototype NCM systems we currently have, to proceed in upgrading to NCM cells. This will improve an existing 73+lb 2.5kWh system, reduced to a 48lb 3.1kWh system at a 20% lower price. The effort can be measured with the following milestones
* Produce a desirable case redesign. Approach is to go all Plastic enclosure
* Reduced UserInterface. ON/OFF switch, LED power meter (possible dual OLED screen for wow factor)
* Improved connected, power saving feature above
* reduced wiring harness complexity, integrated PCB for all interconnects possible, eliminate PCBs
* Diagnostic tools for service centers
* Mobile application (alerts and SOC notifications built in, perhaps Actuator control additional)
* Cloud Service - location and historic analytics tracking. (global state awareness by owner or services)

# Next Generation
Caution to not over invest or fixate on the existing system is challenged based on the problem to solve. Relationship with Intersil has proven that their IC can reduce BMS cost nearly 50% and provide more features integrated into the IC that we currently have as external discrete components. This can prove to get into more price competitive industries and lower powered battery products. 

# Other
Other topics other than battery include, but not limited to
* Inverter 
* Charger integration
* Solar MPPT controller
* Genset controller, Land/Shore power management
* Cluster power applications
* Actuator applications

