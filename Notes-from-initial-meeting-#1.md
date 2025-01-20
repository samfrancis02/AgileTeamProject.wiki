3 main areas: ATM app, Server app to act as transaction switch, Network Simulator 
3 repos for each area
High level reqs
    create an atm application
    fill screen ui mouse / touch
    simulate card entry and dispense
    connects to transaction swithc thru api 
    menu with 2 options- cash withdrawl
    balance enquiry
 
server application that acts as transaction switch
exposes api which atm connects to and calls
log file for transaction flow
route to network sim and return reponse from sim

network sim:
 mock up of a network transaction switch will connect to
 see transaction flow thru log file
 automatically approve the transaction and return a response

client wants 3 areas to run of different machines

Data being handled
 card no
 expiry data
 ATM id
 unique transaction id
 pin
 withdrawal amount

Accessibility features Q+
Any technologies or frameworks used within the company which you would like to keep consistent+
Which of these requirements, if delivered would provide the biggest short term benefits to NCR, similarly which of these requirements would not effect business operations if not delivered  
Performance limitations, memory and time constraints?+
More info on API

Flow for ATM:Simulate card entry->
 Ask for pin --> Rejected Back to start
             --> Accepted to new Screen with view Balance and get cash
--> User makes request: goes to transaction switch
-->Routing engine takes request to correct location
--> Bank verifies request and sends response to application
Need to think about:
- Security: open up secure channel with transaction switch using TLS (3 way handshake)
- Logging: must save all actions to a .txt file
- Do we check pin straight away (another point to interact with transaction switch) or do we only validate pin when doing something critical ie. check balance or withdraw cash 
- How do we deal with transaction on a different network, does transaction switch initiate connection with network server when required or is network server always listening
-Should visa and and mastercard be clients added to network simulation






