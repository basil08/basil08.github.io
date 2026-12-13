---
title: "OCaml, MyCaml: An academic pilgrimage"
tags:
categories: 
series: "Tech"
date: 2026-12-12T19:00:44+05:30
---


{{<dropcap>}}I do not remember{{</dropcap>}} how I ended up finding out about [FP Programming Languages Winter School][0]. I think I was just randomly browsing the web, found the page and decided to apply. I feel excited about the schedule. I knew some of the concepts from my past uni courses on PL and Formal verification and saw some as extensions. It would be a not-so-gentle recap and more, giving me enough fodder to get out of my stupor of writing that type inference engine for lambda calculus (or so I thought).
 
As I had imagined, I got in and booked my train ticket from BLR to MAA immediately - Vande Bharat both ways. It would be a 4-hour-ish journey. Comfortable. Due to some work engagements, I had to cancel my return train ticket and book a flight, but that’s just a detail. I am, in fact, writing this post sitting at the airport. 

**Acknowledgements**: I thank KC sir from IITM for spearheading the program along with Durvasa (thanks for tolerating my blabbering and the advises), Alina, Naveen, and the IITM team for organizing the school. I know how hard it is to organise something like this and I commend the efforts.  

{{<figure src="/img/fpiitm/3.jpg" caption="Winter school Dec 2026">}}


# Day 0

I arrived at Chennai railway station around 12 noon on Dec 6th. The school was from Dec 7th to Dec 11th at the Dept. of CSE at IIT Madras campus. This was my second time visiting Chennai - the first time was for Inter IIT Tech meet, and I stayed at IITM then, as well. One of the major differences I noticed was how people were so civil as opposed to say Delhi. This time was no different. 

I noticed the cab driver who spoke in English with me. He was too chill. It almost felt as if he was doing it for fun and not to maximise profits, just enjoying the process on a Sunday. 

Anyways, he patiently dropped me off at Ganga hostel and I was feeling slightly ill. I wanted to sleep but I knew that if I didn’t go to the beach on Sunday, I won’t be able to go at all. I really want to see the beach so after a quick nap, I booked an auto for the Eliot beach hoping to catch the sunset. It was too late but I just sat on the beach and listened to some songs and had a solo karaoke session - it felt nice. 

{{<figure src="/img/fpiitm/0.jpeg" caption="Looking towards the Bay of Bengal.">}}

At the beach, one can think of everything and still think of nothing. The breeze was refreshing and laced with the songs of the sea. There were families and couples and people with their loved ones. I felt slightly alone. 

I saw a lanky girl with other folks bathing in the waves. I noticed how she was standing even if strong well-built men were being grounded by the waves. Whenever the waves came, the men froze in place and hence were washed away. But the girl just slightly lifted her feet, letting the waves carry her and hence was left standing. It reminded me of Rebecca Atriedes, mother of Paul from Dune when she talks about fear in her “Litany against fear” monologue. 

On my way back, the auto driver said “Excuse me” after he sneezed. I borrowed a bicycle from a friend. The mess food was…horrible. It was a notch below IIT Delhi even and IITD mess food is barely edible. I just switched off my brain whenever I entered the mess. I don’t even know what was served, why was it served. I just ate food solely because it was a bodily requirement. There was Zaitoon (Arabic for olive) also and I picked up a milkshake. All those memories of chilling with my batchmates at Zaitoon back in 2023 came back. 

# Day 1

As much as I want to say that I had great experiences and made beautiful memories, I didn’t. This was an academic pilgrimage. And in pilgrimages, we don’t worship pleasure and glamour. We worship God and all that he has made beautiful in this world like mathematics. A pilgrimage is an invitation for introspection and reflection. The last five days were no different for me. 

I learnt a ton from the instructors, I had some stimulating discussions with folks around, my social anxiety made me incredibly uneasy but I tried to persist as much as I could, and recollected myself. I also realised it is so easy to lose sight of the larger goals in one’s life when we engage in the mundane of the day-to-day, it is so hard to not fall into mediocrity and to retain the spark and curiosity intact.

I was practically buzzing with excitement and looking forward to day 1. I woke up around 7 am and got around 6 hours of sleep - trying to get my sleep schedule in order. I spent an hour trying to do some reading and went to get breakfast. It is slightly different in IITM that they have a dedicated mess building called Himalaya as opposed to IITD that has a mess in every hostel. I had some poha and some chocos and then went straight to the CS department.

The schedule was 2 blocks of lecture with a lunch break for ~90 mins in between. Each block had 2 lectures of approximately 90 mins (scheduled 1 hr 20 mins) with a 15-20 mins coffee break in between.

The topics were type systems, Rocq, abstract interpretation in eBPF, symbolic verification of network security protocols, JIT compilation, and concurrent logic. I felt that the curriculum struck a beautiful balance between theory and applications. The instructors were from IITB, IITM, IITD (our very own Vaishnavi ma’am), CMI, Purdue, and so on.

Almost all of these topics are graduate level material but the instructors could not assume stuff so they started from the basics which took time from the actual meaty stuff. For example, Suresh sir from CMI spent too much time on Hoare logic, thus taking away time from separation logic and its application to concurrent system verification, Suresh sir from Purdue spent too much time on STLC which took away time from more interesting topics like substructural logic and we never got to refinement types sadly. 

On the other hand, pacing for some other courses was interesting. I was struggling and trying to absorb as much as I could from the Rocq tutorials because it was my first exposure to a proof assistant. I couldn’t wait to implement, build on, and think more carefully about things independently. Towards the last lecture I was tired and weary from the mental gymnastics. The seat on the borrowed bicycle was too high and it kinda hurt. I grabbed from grilled chicken from Zaitoon which was delicious. I was feeling a bit ill and had a fresh burst of infection under my nose. I took an allegra, washed my face and slept early after video calling my parents.

{{<figure src="/img/fpiitm/6.png" caption="The winter school schedule. Source: [here](https://fplaunchpad.org/winter-school-2026/)">}}

# Day 2

Woke up around 7 and tried to do some reading but failed. I wanted to continue working on the Rocq workbook. 

I was unable to get a center seat last day as I was late with the registration process so I reached early and grabbed a front seat (Yeah, I _am_ that kind of a student). We were introduced to two new modules by two new profs - Suresh J teaching type systems and NG sir teaching eBPF and how abstract interpretation is used for statically analysing eBPF bytecode. In the middle there was a coffe break and I gulped down two cups to keep me awake. Finally lunch and then another 3 hours of intense mental gymnastics. In the middle another coffee break and I was literally injecting myself with coffee to stay awake. 

I reached my hostel room, which was on the 3rd floor and almost felt like a prison cell, and was greeted to a bunch of Slack messages fro SAFL. I answered those and lazed around with some homework. I had a check-in for 30 mins with SAFL team. The mess food was okay. A thought struck me that I like the academic life, the supposed anonymity of oneself is easy, one can chose to reveal or hide parts of themselves, there is (probably) less guile or a more amenable form of it. The campus is unusally conducive to thought. There are lush green covers, age old trees with dangling branches (no pun intended), beautiful deers, monkeys, and an entire biome within the campus. It’s hard to believe it’s in the middle of a metropolis. I like it. 

Today also ended in zero interaction with the other cohort participants. I get social anxiety. Although I did muster the courage to ask two questions in class. 

{{<figure src="/img/fpiitm/2.jpeg" caption="The lush IITM campus." width="300px">}}


# Day 3

I don’t know what happened but I musted the courage to ask a person about their college during coffee break! He turned about to be from IITD and we had a good chat about his work on constraining partially generated code strings to generate valid code. And then more folks joined in and all of a sudden I have friends! It wasn’t as intimidating as I thought.

I don’t know what happened but my cycle chain came off. It was a very intellectually stimulating day. I ended up chatting with a PL PhD student about OCaml, DSLs, the relevance of PL (spoiler alert: it is very important), lots of [Library of Babel][1] stuff, and exchanging experiences about firefighting in prod. He worked at AWS and another place. 

There was supposed to be an “outing” to the heritage center which I skipped but had good food (finally) at the dinner. I slept late as I had to talk to some friends.

# Day 4

I woke up sleep deprived. I was suboptimally present in class and was mentally tired. Some of the sessions were okay. The first set of modules were done and we had a new set of instructors talking about JIT compilation and how it makes Java “faster than C”. I mean, I respect folks who do this but it is probably not what excites me the most. I was looking forward to SP Suresh’s lectures on formalizing and verifying concurrency logic but we never got to it as we kept talking about Hoare logic. The only stimulating lecture for me was Vaishnavi ma’am’s lecture on securing network (or communication) protocols via symbolic verification.  

Lecture duration was taking a toll on me. I didn’t seem to have the same level of endurance as I used to back in first and second year. Maybe I _am_ getting older. 

I needed atleast 2 cups of coffee before each lecture to stay active. Today I drank 5 cups of coffee through the day.

# Day 5

{{<figure src="/img/fpiitm/5.jpg" caption="Me (having a lot of fun clearly).">}}


I think I started feeling sick and honestly just wanted things to end. The only good thing was Vaishnavi ma’am’s final lecture on translating the notion of secrecy into a type system and then deriving terms. Cute. I honestly just sat through the other lectures and was trying to locally run Qwen on my model after getting a jumpscare about how the US might start regulating open-weight models. They gave me a certificate at the end which was nice. 

I was glad that I had my flight back to BLR and would hopefully sleep on my bed (which I did). One of the students from IITM helpfully pointed to go to the Velachery gate for an Uber as they don’t come inside the campus. One of them cancelled on me.

I grabbed a salad bowl from Subway at the station, called folks, and fired up my Gdoc to write this. 

# Was it worth it?

Yes! I think there are very few places were smart people gather and exchange knowledge at such a high rate. In that case, I think the winter school was counterfactually one of the best ways to spend my week. I am also kinda pissed I couldn’t go to NeurIPS even after an acceptance due to funding issues. One can try to self-study but at one point, it becomes instructive to sit in a lecture and be mentored by someone who has absorbed and nudges you to think more efficiently about hard to grapple with concepts. At least that setup works for me, I suppose. 

# What next?

I have my lecture notes and a ton of side projects that I wish to build up on - writing a type inference engine for a STLC, writing my own theorem prover, reinvigorating my love for distributed systems and implementing some of the more famous protocols like Paxos and Raft maybe. In other words, I have a lot of work to do!

PS: If you are interested in the material, it's all [available online][2].

{{<youtube id="zwv9Mpkr2gI">}}
 

[0]: https://fplaunchpad.org/winter-school-2026/
[1]: https://en.wikipedia.org/wiki/The_Library_of_Babel
[2]: https://www.youtube.com/@fp_launchpad/streams