1. Less evident modularity – Modularity is the key to agile/scrum. Modular design comes naturally for software but must be designed into hardware systems through stable fixed interfaces

Actually software can be very monolthic, too. Not so stable interfaces are the biggest problem for software. That is the reason for methods like test driven development which intends to create and test stable interfaces. Whenever you here someone say: "I need to write this application again", it is mostly because the architecture was not very modular.

2. Longer Design Cycles – Scrum operates around short design sprints of 2 to 4 weeks. Where software can be decomposed into small functional blocks for focused effort, this is more difficult for hardware systems.

The agile manifesto states: "Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale." Substituting that for devices could also mean couple (of very few) years. It is meant to have a short Time-To-Market and having the chance to make money and getting feedback from a sold product. Comparing Toyota (meaning lean which is similar to agile in some aspects), they have as average developing cycle per car 18! month. Because they don't allow changes when going to industrialization and they think in models of the same model series. See Prius for example, there are always releases with small steps in between. 
3. Higher functional interdependence – Software products evolve through multiple features. Functions are generally not additive for hardware systems and cannot independently be added.

Indeed, but in software also you have to figure out the architecture drivers first and work on them. Introducing features late in the process which require another architecture can also be a killer here (maybe only after many releases). Actually agile teams require very good architectural skills, meaning experience otherwise the software product is doing hard with evolving😉 
4. Poor refactoring opportunities – Software is often refactored, rewritten to be made simpler. Redesigning hardware is usually more costly, and simplification is more time consuming.

That is a point. This requires good creative workshops at the beginning, set-based concurrent development within feasibility phase, and a common commitment, what to deliver at the end of feasibility phase. See point 2. Again think of industrialization phase as a kind of sprint, which is also fix.
5. Higher need for specialization – Hardware design generally requires specific domain knowledge and experience reducing the opportunity for other team member to “Swarm” and assist on tough issues as is often possible during software design.

That is partly true. Whereas I made everything from configuring Databases to writing Linux drivers, you have hard to learn specialities for SW, too. Of course hardware is more specialized. But actually the agile team needs all competences needed to do it's job. And with time it should learn how to handle bottlenecks. In case one Scrum team can't do the whole job, you can use scaled agile frameworks to organize more teams. Furthermore Lean Principles show strategies how to tackle that fact.

6. Longer time to demonstrate function – The time needed to demonstrate function is higher for hardware than for software.

I disagree. With rapid prototyping methods it is even possible for hardware to be faster then software. Depending on what you want to show. But a design prototype of wood of an infusion pump can be made within one day. Functional prototypes of parts of the product similar fast by means of a 3D printer. Don't stick to your LaMus and FuMus. Build up what need to prove. The most critical things firs.
7. Higher cost of change – The cost of change is generally higher for hardware and gets worse as the project progresses. This is not the case for software.

As explained above, if the SW architecture is bad you will have similar effects. But therefor mechanic engineers have processes like the PEP, see also point 2. Maybe the PEP can be much more LEAN:)
8. More demanding range of operation – Hardware must work over a range of time and environmental conditions which is not the case for software.

Which demands more testing. Which demands high use of (test) automation (which could mean SW architecture and electronic features need to provide the possibility for automated long-time performance or conditional tests.
9. Different testing demands – Software is tested by designing more software that can be included in the code. Hardware often needs specialized equipment that must also be designed and built.

In fact you have to build up your test processes for SW also. Static and dynamic testing. Actually I don't understand  " Software is tested by designing more software that can be included in the code". Software is tested by tests, analyzing or reviews. More specialized equipment may be true but it's worth it. Besides, reviews (of the product, not the docu) are a cheap way to have at least some testing.

10. More secondary design activities – Hardware development requires the design of; 1) the product, 2) the manufacturing process, 3) the test equipment, 4) the supply chain, 5) the documents and 6) the management and integration of all the above.

Depends. Besides point 2 and 4 all points also apply for pure software. For automotive software all points apply for firmware. 

11. More challenges in developing specifications – User stories drive software development but many hardware specifications are technology and system driven, and while indirectly serving the user, require detailed attention.

User Stories are a communication tool to discuss what to do. You will end up with requirements (in the redulated domain) also for software. Besides, security and safety features are also system driven and you need many requirements, too, and are also only indirectly serving the user. 
12. Higher difficulty providing a task is done – Scrum require completing tasks during each sprint. Demonstrating, prototyping, and testing are often more difficult for hardware than software.

True for serialization phase. I think not so true for feasibility (see above). 
13. Higher price of premature commitment – Agile encourages a build-measure-learn philosophy. This can lead to premature commitment rather exploring multiple alternatives. It is counter to the Lean philosophy and can lead to costly late changes during hardware design.

For exploring multiple alternatives you have the feasibility phase. Actually multiple alternatives is something where SW can learn from HW. It is even described in the SAFE framework (set-base design, see below). Build-Measure-learn can also be applied to multiple alternatives, only that you measure concurrently. 

Set-Based Design - Scaled Agile Framework
Assume variability; preserve options. —SAFe Lean-Agile Principle #3 Set-Based Design System development can be described as a process of continuously converting uncertainty to knowledge. No matter how well a system is initially defined and designed, real customer needs and technological choices are both uncertain and evolving. Therefore, understanding how a system needs to be implemented ...
www.scaledagileframework.com



Further notes:

The real difficulty to develop hardware in an agile way instead of software is basically, because hardware is so different from each other (meaning other things: Tooth brush not equal to car, e.g.) and you can't just use the standards and methods of one domain for another.



IMO agile keys are communication and automation. 



Ulman explains this in a book "Scrum for hardware" development:

don't think of Scrum == Agile, you can be agile without doing Scrum
the predecessor of Scrum described for mechanical development in Japan, e.g. Honda (https://hbr.org/1986/01/the-new-new-product-development-game)

I only experienced very few SW teams where I'd say they master agile

Maybe agile hardware development is a bigger challenge, but it is possible and IMO worth it

As agile was invented by software guys, also most methods are better working for software. Looking at lean principles, can help here (development, not manufacturing), e.g.:



 https://www.amazon.de/dp/B0038YY1EQ/ref=dp-kindle-redirect?_encoding=UTF8&btkr=1

https://www.amazon.de/Toyota-Product-Development-System-Integrating-ebook/dp/B08KSGXJVB/r

The Toyota Product Development System: Integrating People, Process, and Technology (English Edition) eBook : Morgan, James, Liker, Jeffrey K.: Amazon.de: Kindle-Shop
The Toyota Product Development System: Integrating People, Process, and Technology (English Edition) eBook : Morgan, James, Liker, Jeffrey K.: Amazon.de: Kindle-Shop
www.amazon.de




The Lean Machine: How Harley-Davidson Drove Top-Line Growth and Profitability with Revolutionary Lean Product Development (English Edition) eBook : Oosterwal, Dantar P.: Amazon.de: Kindle-Shop
The Lean Machine: How Harley-Davidson Drove Top-Line Growth and Profitability with Revolutionary Lean Product Development (English Edition) eBook : Oosterwal, Dantar P.: Amazon.de: Kindle-Shop
www.amazon.de







The New New Product Development Game - Harvard Business Review
The rules of the game in new product development are changing. Many companies have discovered that it takes more than the accepted basics of high quality, low cost, and differentiation to excel in ...
hbr.org
