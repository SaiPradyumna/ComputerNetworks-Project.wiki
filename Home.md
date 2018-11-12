# Improving the Start-up Behavior of a Congestion Control Scheme for TCP
## Project Overview
### Team:
 Gonapa Sai Pradyumna (16CO220)<br/>
 Lokesh Manideep (16CO213)<br/>
 Prasanth Sagar (16CO225)<br/>
### Mentor:
Mohit P.Tahiliani
### Abstract:
Changes to congestion control scheme in current tcp implementations to improve its behaviour during the startup period of TCP connection. The control scheme uses SlowStart,Fast Retransmission and Fast recovery algorithms. During Startup period because a TCP sender starts with default parameters it often ends up sending too many packets and too fast,leading to multiple losses of packets from the same window.The recovery from losses during this startup period is often unnecessarily time consuming. The current Fast Retransmit algorithm, when multiple packets in the same window are lost, only one of the packet losses may be recovered by each Fast Retransmit; the rest are often recovered by Slow-start after a usually lengthy retransmission timeout. We make changes to the Fast Retransmit algorithm so that it can quickly recover from multiple packet losses without waiting unnecessarily for the timeout and in slow start instead of using default value for sshtresh we use better initial value to curtail the surge of packets.
### Reference 
```
http://dl.acm.org/citation.cfm?id=248180
J. C. Hoe, “Improving the Start up Behaviour of a Congestion Control Scheme for TCP” Proceedings of ACM SIGCOMM.
```

## Weekly Progress
### Week1(13 Oct-19 Oct):
In this week we read about the paper “Improving the Start up Behaviour of a Congestion Control Scheme for TCP”.We didnt understand some of the concepts earlier.So we searched about the terms like slow start,fast retransmit and learnt about them in internet.Read the paper again and this time we could understand the concept
### Week2(20 Oct-26 Oct):
We skimmed through paper and updated the readme file about the concepts that we learnt and the objectives we need to achieve.We approached one of the TA's and explained her our project.She told how to proceed further.We started finding where Slow start and fast retransmit are implemented in ns3.We also started writing differences between normal slow start,fast retransmit with proposed modifications.The file link is provided https://github.com/SaiPradyumna/ComputerNetworks-Project/blob/master/hoes%20model%20differnces.docx
### Week3(27 Oct-2 Nov):
We found where slow start and fast retransmit are implemented.Slow start is declared in src/internet/model/tcp-congestion-ops.h and defined in /src/internet/model/tcp-congestion-ops.cc as a function of class TcpNewReno.Fast Retrasnmit is declared in /src/internet/model/tcp-socket-base.h and defined in /src/internet/model/tcp-congestion-ops.cc.Started modifying the slow start code.
The modification to be done was updating sshthresh to byte equivalent of bandwidth-delay product. 
#### The Algorithm for calculating bandwidth delay
```
While Ack is received

begin

step 1:if pcount=1
       calculate t1;
step 2:else if pcount=2 
       calculate t2;
step 3:else if pcount=3
       calculate t3;
step 4:t4 = Average(t3-t2,t2-t1);

step 5:bandwidth=(segment size)/t4;

step 6:bandwidthdelay=bandwidth*rtt;

end
```
Now update ssthresh with bandwidthdelay 

### Week4(3 Nov-9 Nov):
Completed modifying slow start code and tested for it in fifth.cc.Some unexpected outputs were generated.Approached TA's to discuss about the errors in output.Parallely we started modifying fast retransmit phase.
Completed slowstart.

### Week5(10 Nov-till date)
Implemented modified fast retransmit and tested it on ffth.cc.Trying to analyse graphs produced by fifth.cc in wireshark

