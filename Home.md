# Example 1: ATM Machine
1. Hardware[edit]
1.  
1. A block diagram of an ATM
1. An ATM is typically made up of the following devices:
1. •	CPU (to control the user interface and transaction devices)
1. •	Magnetic or chip card reader (to identify the customer)
1. •	a PIN pad for accepting and encrypting personal identification number EPP4 (similar in layout to a touch tone or calculator keypad), manufactured as part of a secure enclosure
1. •	Secure cryptoprocessor, generally within a secure enclosure
1. •	Display (used by the customer for performing the transaction)
1. •	Function key buttons (usually close to the display) or a touchscreen (used to select the various aspects of the transaction)
1. •	Record printer (to provide the customer with a record of the transaction)
1. •	Vault (to store the parts of the machinery requiring restricted access)
1. •	Housing (for aesthetics and to attach signage to)
1. •	Sensors and indicators
1. Due to heavier computing demands and the falling price of personal computer–like architectures, ATMs have moved away from custom hardware architectures using microcontrollers or application-specific integrated circuits and have adopted the hardware architecture of a personal computer, such as USB connections for peripherals, Ethernet and IP communications, and use personal computer operating systems.
1. Business owners often lease ATMs from service providers. However, based on the economies of scale, the price of equipment has dropped to the point where many business owners are simply paying for ATMs using a credit card.
1. New ADA voice and text-to-speech guidelines imposed in 2010, but required by March 2012[67] have forced many ATM owners to either upgrade non-compliant machines or dispose them if they are not upgradable, and purchase new compliant equipment. This has created an avenue for hackers and thieves to obtain ATM hardware at junkyards from improperly disposed decommissioned machines.[68]
1.  
1. Two Loomis employees refilling an ATM at the Downtown Seattle REI
1. The vault of an ATM is within the footprint of the device itself and is where items of value are kept. Scrip cash dispensers do not incorporate a vault.
1. Mechanisms found inside the vault may include:
1. •	Dispensing mechanism (to provide cash or other items of value)
1. •	Deposit mechanism including a cheque processing module and bulk note acceptor (to allow the customer to make deposits)
1. •	Security sensors (magnetic, thermal, seismic, gas)## 
1. •	Locks (to ensure controlled access to the contents of the vault)
1. •	Journaling systems; many are electronic (a sealed flash memory device based on in-house standards) or a solid-state device (an actual printer) which accrues all records of activity including access timestamps, number of notes dispensed, etc. This is considered sensitive data and is secured in similar fashion to the cash as it is a similar liability.
1. ATM vaults are supplied by manufacturers in several grades. Factors influencing vault grade selection include cost, weight, regulatory requirements, ATM type, operator risk avoidance practices and internal volume requirements.[69] Industry standard vault configurations include Underwriters Laboratories UL-291 "Business Hours" and Level 1 Safes,[70] RAL TL-30 derivatives,[71] and CEN EN 1143-1 - CEN III and CEN IV.[72][73]
1. ATM manufacturers recommend that a vault be attached to the floor to prevent theft,[74] though there is a record of a theft conducted by tunnelling into an ATM floor.[75]
1. Software[edit]
1.  
1. Although the operating system has been off support by Microsoft for over four years as of August 2018, a significant number of cash points still use versions of Windows XP, as seen with this machine at a branch of Tesco Express in Slough, Berkshire.
1. With the migration to commodity Personal Computer hardware, standard commercial "off-the-shelf" operating systems and programming environments can be used inside of ATMs. Typical platforms previously used in ATM development include RMX or OS/2.
1.  
1. A Wincor Nixdorf ATM running Windows 2000
1. Today, the vast majority of ATMs worldwide use a Microsoft Windows operating system, primarily Windows XP Professional or Windows XP Embedded.[citation needed][needs update] In early 2014, 95% of ATMs were running Windows XP.[76] A small number of deployments may still be running older versions of the Windows OS, such as Windows NT, Windows CE, or Windows 2000.
1. There is a computer industry security view that general public desktop operating systems(os) have greater risks as operating systems for cash dispensing machines than other types of operating systems like (secure) real-time operating systems (RTOS). RISKS Digest has many articles about ATM operating system vulnerabilities.[77]
1. Linux is also finding some reception in the ATM marketplace. An example of this is Banrisul, the largest bank in the south of Brazil, which has replaced the MS-DOS operating systems in its ATMs with Linux. Banco do Brasil is also migrating ATMs to Linux. Indian-based Vortex Engineering is manufacturing ATMs which operate only with Linux. Common application layer transaction protocols, such as Diebold 91x (911 or 912) and NCR NDC or NDC+ provide emulation of older generations of hardware on newer platforms with incremental extensions made over time to address new capabilities, although companies like NCR continuously improve these protocols issuing newer versions (e.g. NCR's AANDC v3.x.y, where x.y are subversions). Most major ATM manufacturers provide software packages that implement these protocols. Newer protocols such as IFX have yet to find wide acceptance by transaction processors.[78]
1. With the move to a more standardised software base, financial institutions have been increasingly interested in the ability to pick and choose the application programs that drive their equipment. WOSA/XFS, now known as CEN XFS (or simply XFS), provides a common API for accessing and manipulating the various devices of an ATM. J/XFS is a Java implementation of the CEN XFS API.
1. While the perceived benefit of XFS is similar to the Java's "write once, run anywhere" mantra, often different ATM hardware vendors have different interpretations of the XFS standard. The result of these differences in interpretation means that ATM applications typically use a middleware to even out the differences among various platforms.
1. With the onset of Windows operating systems and XFS on ATMs, the software applications have the ability to become more intelligent. This has created a new breed of ATM applications commonly referred to as programmable applications. These types of applications allows for an entirely new host of applications in which the ATM terminal can do more than only communicate with the ATM switch. It is now empowered to connected to other content servers and video banking systems.
1. Notable ATM software that operates on XFS platforms include Triton PRISM, Diebold Agilis EmPower, NCR APTRA Edge, Absolute Systems AbsoluteINTERACT, KAL Kalignite Software Platform, Phoenix Interactive VISTAatm, Wincor Nixdorf ProTopas, Euronet EFTS and Intertech inter-ATM.
1. With the move of ATMs to industry-standard computing environments, concern has risen about the integrity of the ATM's software stack.
1. ![pic1](https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Atm_blockdiagram.png/170px-Atm_blockdiagram.png)

## Example 2: Coffee Vending Machine
Coffee Vending Machine.
Automatic regular coffee vending machine including ground coffee powders or coffee beans of different varieties stored in different chambers, separately. When one or more varieties are selected by selection-key operation, coffee powder or powders of the selected variety or varieties are supplied by a predetermined amount into a coffee extractor together with hot water of a predetermined amount, so that a cup of straight coffee of the selected variety or a cup of blended coffee of the selected varieties can be served from the machine. The coffee concentration can be selected by operation of concentration-selection keys, and coffee with cream and/or sugar also can be obtained by cream and/or sugar selection keys which are controlled by a memory storing data on the various supply amounts. When coffee beans are stored in the chambers, the selected amounts of beans are ground in a coffee mill before delivery to the coffee extractor.

 Description of the Prior Art

A vending machine has been well known and used in the prior art wherein instant coffee, tea and/or cocoa powders are stored in respective canister and are selectively supplied by a predetermined amount into a cup together with hot wwater in response to a purchaser's request to serve a desired coffee, tea or cocoa.
An automatic vending machine for regular coffee has also been known wherein ground coffee powder is stored in a canister and is supplied by a predetermined amount to a coffee extractor together with hot water in response to a vending request to serve a regular coffee.
In a certain type of such a regular coffee vending machine, coffee beans are stored in a canister and a predetermined amount of coffee beans is ground by a coffee mill at a vending operation.
In various known coffee vending machines, only one powder can be selected from different kinds of powders or beans contained in canisters at one vending request.
However, if various varieties straight coffees and various blended coffees are selectively available from a vending machine, the vending machine would be quite convenient for purchasers.

Coffee Vending Machine Parts
•	Vending Milk Pump, Capacity: 1.5 - 3.5 Lit/min. ...
•	80w PTC Heater For Coffee Vending Machines. ...
•	Vending Machine Controller BoardAsk Price. ...
•	Vending Machine Heating Element. ...




