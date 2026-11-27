# A Little Bit about Cypher

## Programming Skills (chronological)

### The Start - (2015 - 2020)
- Basic web structure languages - HTML, CSS - (Started - 2015)
- Basic web based vanilla Javascript (Started - 2020)
- Python (Started - 2020) - Django and Flask Frameworks
  
### The Deep Dive - (2020 -2024)
- Node js (Started - 2020)
- C (started -2022)
- Java (Started - 2022)
- Cython and Jython - (Started - 2024)
- Typescript, React Web Framework, Tailwind CSS - (Started 2024)
- MongoDB
  
### The Cypher - (2025 - Present)
- (x86) Assembly Language - (Started - 2025)
- Rust (Started - 2025) - (Current Major Language as of date)
- Reverse Engineering Toolset - IDA Free, Ghidra, Jadx, and OllyDbg - (Started -2026)

Remarks: Currently, I primarily use Rust for everything including microcontroller programming. Don't get me wrong, I am just as surgical when it comes to Python and Typescript. I have done Java and a bit of Kotlin for Android development at some point, but I'm arguably still a noob in it owing to the shift to React Native and very recently, Rust's Tauri Framework. I am, primarily, a Full Stack web developer with emphasis on backend development. I generally hate SQL, cause I like my things ragged, so I stuck to mongoDB.

### Why I chose Rust, regardless of it's "Hard" reputation:
- True, navigating the compiler is hard, but then I am guanranteed that in production, the run will be smooth, seamless, and fast. A guarantee I cannot say javascript or python's async implementation ever gave me before. For those two, there's always that nagging data race that's very difficult to catch even at runtime cause it only happens once in a million attempts. May not be a problem when a server is handling 100 requests a minute, but if that scales to a million, then it has a chance of happening every minute and at that scale of traffic, the race may literally cost millions. 
- I like being in control, Rust gives me low level control without sacrificing memory safety. Programming an ESP32 in Rust is much more safer than doing so in C or C++. As of today, we have discovered that most exploits in many softwares and systems are due to memory errors such as UAFs - (Use After Free) which is literally impossible to have in safe Rust.
- Due to borrow checker, I cannot literally get my Rust program to leak memory unless I explicitly use a Box::leak, which is meant specifically to deliver this functionality. When I write code and it compiles, I know I do not have to check for these errors cause they cannot exist, the compiler will fight me if I have done something I am unaware of, so that in production, I'm sure that everything works as initially planned.
- It's gonna literally save you money. Optimized Rust with mimalloc will literally save you half of the resources you would use compared to if you chose a runtime-managed or garbage collected language like python or javascript
- Garbage collected languages, however productive they may seem, are just that, garbage. Handle memory with a garbage collector, and your memory space is garbage. It'll slow down your program at unpredictable intervals. The real reason why Discord switched to Rust, they realized that the latency spikes of the garbage collector in their system caused too much overhead.

## Cloud Services
- Nginx
- Linux
- AWS, and other cloud platforms
- Kubernetes, Docker containers etc
- Profiling Tools - Autocannon, Pm2

## Networking
- Efficient Network Routing
- Radius, PPPoE, DHCP
- GNS3 - Network Topology Simulator
- Microtik Management Services
- Router Firmware analysis - (unencrypted, also encrypted in some few cases)

## Engineering
I'm a 2026 Bsc. Mechatronic Engineering graduate at Jomo Kenyatta University of Agriculture and Technology
### Honours: Second Class Upper Division

### Skills Acquired
- Electrical and Electronics design - PCB design and fabrication - (KiCAD, Proteus)
- Programmable Logic Controller Programming, HMI integration, and Simulation   - (TIA Portal, WinCC, FactoryIO, EPLAN Electric)
- Computer Aided Design, Computer Aided Manufacturing (CAD/CAM) - (Autodesk Inventor)
- Embedded systems (Microcontrollers) - (ESP32, Arduino, STM32) 
- Communication protocols (MODBUS TCP, MODBUS RTU, PROFINET, UART Serial Interfaces, SPI, I2C)

    
