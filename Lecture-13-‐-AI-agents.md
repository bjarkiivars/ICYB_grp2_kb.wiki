## AI Whistlestop Tour

### Rapid evolution over the last 10 years

* Reinforcement Learning
* Evolutionary Programming/Genetic Algorithms
* Feedback Learning
* Deep Learning
* Human in the Loop (HITL)
* Retrieval-Augmented Generation (RAG)
* Simultaneously increasingly large quantities of data collection...
  * Computer logs
  * Photographs and Film
  * Subtitles on TV/Films
  * Sensor data (temperature, climate, medicine..)

### AI is not just one computer technique.. (ai generated)

Methods for finding solutions within large search or decision spaces
* combinatorial optimization
* mathematical optimization
* bayesian optimization
* evolutionary algorithms
* genetic programming
* genetic algorithms
* particle swarm optimization
* ant colony optimization
* simulated annealing
* monte carlo tree search
* constraint optimization
* neural architecture search
* multi-objective optimization
* black-box optimization

### Chatgpt prompt: "Slide summing up AI techniques"

<img width="504" height="292" alt="image" src="https://github.com/user-attachments/assets/fed8a7a2-26c1-47ab-8569-4815f1f6f8d9" />

### Robotics and Embodied AI

AI systems that perceive, reason, and act in physical environments
* Robot perception
* Robot manipulation
* Motion planning
* navigation
* simultaneous Localization and Mapping (SLAM)
* Autonomous Vehicles
* Drone autonomy
* humanoid robotics
* robot learning
* vision-language-action models (VLAs)
* sim-to-real transfer
* embodied reinforcement learning
* multi-robot coordination
* human-robot interaction
* soft robotics intelligence

### How does AI provide this answer (officially)?

<img width="514" height="319" alt="image" src="https://github.com/user-attachments/assets/c9507a2f-5d29-42f0-93ec-7cf05e600e45" />

### Other inputs

* First part of the 21st century has created massive amounts of data
* eg. Icelandic parliament
  * All sessions recorded and transcribed into Icelandic
  * Source for local efforts in training Icelandic models
  * Also subtitles from TV, films, etc.
* Large corpus of pirated books and papers (scihub, torrents, etc.)
* Purchased and scanned second hand books
* Public databases - court cases, etc.
* Github (Purchased by Microsoft)

### In addition - companies are mining..

* Questions and conversations with AI
  * eg. Interviews for expert AI writing positions
* Requesting data from users if available
* Supervised self-re-training
* A/B testing of responses with humans in the loop
* Adding internal datasources (RAG)
* Ansible collections of bash/powershell system scripts
* Exam and problem set databases (Chegg´s)
* Standards, CVE, oodles of powerpoint presentations
* Input from paid "Experts

---

## AI ’Training’

<img width="503" height="344" alt="image" src="https://github.com/user-attachments/assets/480e7fcc-594d-456c-87d3-c32d1c1c0966" />

### Anthropic and Iceland announce one of the world's first national AI education pilots

<img width="505" height="269" alt="image" src="https://github.com/user-attachments/assets/7d9422f2-4dca-4509-93e0-e6331af52582" />

<img width="503" height="294" alt="image" src="https://github.com/user-attachments/assets/bef0c528-2b72-4352-81ba-31d999cc307b" />

### Back of the envelope

* Expert training rates range from $10-250 an hour
  * Let’s say an average of $100
  * Ranges: $10 Police experience $250+ specialised medical
* Micro1 advertises full time staff of 180
* Assume all of $1 billion paid out to "experts"
  * 5000 Full time employees
  * Or 10-15000 part time.
* Similar projects pop up distributed over several companies
* Some obvious questions:
  * What if the answer is wrong? Or not quite right.
  * How many people created existing WWW content?
  * How do we keep all this updated?


---

## Training Data

<img width="532" height="327" alt="image" src="https://github.com/user-attachments/assets/945a4362-247d-449a-8ffe-597859dc9cec" />

<img width="522" height="385" alt="image" src="https://github.com/user-attachments/assets/b6e22457-e921-406f-aa45-58056bebb8fb" />

<img width="523" height="297" alt="image" src="https://github.com/user-attachments/assets/e7ff39c7-f9e3-482a-8c0f-897eba72f83f" />

<img width="525" height="323" alt="image" src="https://github.com/user-attachments/assets/977fee22-7c95-48e1-affa-f3a619f0b1ad" />

<img width="526" height="384" alt="image" src="https://github.com/user-attachments/assets/f1b8b180-64cb-4844-bebb-9c7b6b9999a9" />


---

## Eternal November: Coding Agents

### What is an Agent

<img width="468" height="305" alt="image" src="https://github.com/user-attachments/assets/6ae331c5-5c6d-4cf3-a840-25b765922f53" />

### What is a real time program?

```C
while ( true )
{
    int t = gettime( )

    if ( t % 30 ) == 0 )
    {
        eventlist = getEventlist( ) ;
        if ( eventlist != null )
        {
            service ( eventlist ) ;
        }
        else
            continue ;
        }
}
```
### Taxonomy of Agents

<img width="469" height="264" alt="image" src="https://github.com/user-attachments/assets/f2176b10-77c9-4f1f-9634-50cea96711df" />

<img width="485" height="278" alt="image" src="https://github.com/user-attachments/assets/a7e075c3-8096-4229-a8ed-fa4e43821771" />

### What is a token?

<img width="482" height="335" alt="image" src="https://github.com/user-attachments/assets/68a2a6db-d777-4ce0-b3cb-c026a2f07db3" />

### What can be done with this information?

* Input side(Customer): very crude way to charge for useage
* AI Company side:
  * Can now link Input to Output load
  * i.e. 7-9 tokens for line above vs cost to service request
  * Detect looping
  * Monitor costs and try to improve (also include GPU load etc.)
  * Increase costs? All those internal "thinking"prompts also count
  * Also crude, but something is needed
* Implies:
  * Individual users have different loads
  * Could target high load users - encourage/discourage them
  * i.e. token usage resets

### An Example Coding-Agent

<img width="522" height="323" alt="image" src="https://github.com/user-attachments/assets/3fda4a0e-0e9f-4afa-a672-e64dc432f4b4" />

<img width="514" height="382" alt="image" src="https://github.com/user-attachments/assets/b5d91e37-f3c2-4b33-8aff-8b9c10fb12e3" />

<img width="519" height="318" alt="image" src="https://github.com/user-attachments/assets/21852adc-82d4-4648-a8ed-52004a4b6f31" />

<img width="526" height="300" alt="image" src="https://github.com/user-attachments/assets/ec18bf29-b843-48e5-9579-d1dc2d51e13c" />

<img width="522" height="386" alt="image" src="https://github.com/user-attachments/assets/a9474eeb-4243-499b-afb0-8ec7c925e2c9" />

### ARTEX

```
What is ARTEX?
An open-source, self-hosted AI agent harness written in Go (with a
Next.js console and PostgreSQL backend) that automates end-to-end
penetration testing from natural-language objectives.
```
| Core Architecture | Capabilities & Threat Context |
| ---- | ---- |
| **Model-Agnostic**: Connects to external APIs (e.g., Claude, GPT, DeepSeek, local agents).| **Primary Focus**: Web app & API flaws (SQLi, XXE, SSRF, IDOR, auth bypass, credential stuffing). |
| **Planner Agent**: Breaks plain-language goals into actual attacks| **Dual-use Reality**: Released July 2026 for authorized testing; original repo removed Oct 2026 after widespread abuse |
| **Worker Agents**: Uses standard tools (e.g. **nmap**, scanners) and custom MCP plugins. | **Impact**: active forsk remain widespread; enables machine-speed intrusions and sub-3-hour privilege escalation |
| **Shared State**: Logs discoveries in an asset graph and exploration graph | N/A |

### Did we have the safe internet use talk yet?

* Artex is withdrawn in October 2026 due to widespread attacker use
* Approximately 1500 hits on github for Artex (i.e. artex clones)
* Many of which have probably been back doored.
* Do not run this on any computer you care about.
* Or your home network.

<img width="525" height="368" alt="image" src="https://github.com/user-attachments/assets/addcdf4b-658f-4fc3-a589-791fcefee334" />

<img width="523" height="378" alt="image" src="https://github.com/user-attachments/assets/4c17cb60-5a51-4228-9f58-eb75c51d3aca" />


---

## AI or UI

```
A lookup table isn't intelligent
Neither is a natural language user interface
... but it does make using computers easier
```

<img width="532" height="296" alt="image" src="https://github.com/user-attachments/assets/4a87cdc2-ee94-49b5-a51e-e95020d8adf6" />

### Process flow for mortgage authorisation at a small bank

<img width="519" height="314" alt="image" src="https://github.com/user-attachments/assets/772306b1-808f-418c-98ea-3045bc2b313b" />
