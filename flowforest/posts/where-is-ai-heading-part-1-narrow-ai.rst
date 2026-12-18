.. title: Where is AI heading - part 1: narrow AI
.. slug: where-is-ai-heading-part-1-narrow-ai
.. date: 2026-12-18 2:00:59 UTC+02:00
.. tags: AI, AI-overview, narrow-AI
.. category: 
.. link: 
.. description: 
.. type: text
.. has_math: true

.. |nbsp| unicode:: 0xA0 
   :trim:

.. raw:: html

    <embed>
      <p class="show_if_not_teaser"; style="display:none;"><strong>Reading time</strong>: ~20 minutes.</p>
    </embed>

In a very broad sense, AI models can be divided into two categories:

* **Narrow** AI models, which perform one (or a few) specific functions.
* **General-purpose** AI models, which are intended to perform a variety of tasks.

Note that this definition does not focus on how well the AI model performs a task; it focuses on what the model is *intended to do*.

To give a concrete example, any AI model behind a modern chatbot (a *Large Language Model*, or *LLM*) is a general-purpose system.

.. TEASER_END

An example of a narrow AI system would be an *image classifier model*, which has one purpose only - it takes images as input and classifies them
based on what is present in the image.

In this post, we will focus on narrow AI models. One may ask: if LLMs are everywhere nowadays, why should we care about narrow AI?  

First of all, for many people the word “AI” has become synonymous with LLMs. I think that this is rather problematic and makes it extremely hard to have meaningful 
public discourse about the risks and benefits of AI systems and their regulation. A lot of valid and difficult questions about LLMs (in particular about 
their safety and alignment) are either non-issues or are much milder for more narrow AI systems.

Energy efficiency is another major factor. To see why, let's compare how much energy (in 
`joules <https://whateverconverter.com/glossary/joule/>`_)
it takes to identify the contents of a single image:

* For a typical **narrow** AI system, the energy usage falls in the range of 0.05-2 joules 
  (`more details <https://arxiv.org/pdf/2412.09731>`_) - the equivalent of a household LED lightbulb shining for less than 0.1 seconds (essentially, one blink of an LED).
* For an LLM, the same classification task could be ~200-300 joules (`more details <https://arxiv.org/abs/2311.16863>`_). 
  If the answer is given by the LLM in conversational format, the answer can easily be more than 10 times longer, bringing the energy usage to over 3000 joules - 
  the LED lightbulb shining for 4 minutes straight.

The difference is mind-blowing: using an LLM for the same task uses **~3000** times more energy!

.. raw:: html

   <embed>
      <details>
         <summary>Click here for a deep dive - where does the 3000x energy difference come from?</summary>
         <ul class="simple">
         <li><p>A major factor is that the conversational answers take a lot more energy to produce - and LLMs <em>love</em> to be wordy.</p></li>
         <li><p>Even if the classification result is provided without unnecessary clutter (“A golden retriever sitting on the grass at sunset”), LLMs still build up
         the answer word by word, using up a considerable amount of energy to produce each word
         (<em>to be more precise, the answer is built up using chunks of words, called tokens - more about that in the next blog post</em>).</p></li>
         <li><p>Unlike lightweight traditional models, LLMs require power-hungry GPU clusters to process requests.</p></li>
         <li><p>The architecture of LLMs is vastly heavier - evaluating their billions of parameters requires far more layer-by-layer 
         computation than a narrow AI system.</p></li>
         </ul>
         <p style="font-size: 0.8em;">There are many estimates for LLM energy usage in different contexts, some lower and some significantly higher 
         than the source I linked above (which gave an estimate of ~200-300 joules). 
         I chose this source, since it looked at classification tasks specifically and it represented a middle ground between some of the more extreme 
         (both low and high) estimates; the highest estimates reached 10'000 joules.
         Of course, as model sizes continue to grow, they will become even more energy-intensive.</p>
      </details>
   </embed>

For those reasons, I think everyone should keep in mind that:  

.. math::

  AI \neq LLM.   

In general, whenever there is a narrow AI model that solves a given task as well as a general-purpose AI model, I recommend
using the narrow AI model.

Crucially, narrow AI systems have produced (and continue to produce!) many impressive results. In the section `What has narrow AI given us?`_
we will look into several examples from Google DeepMind that predate the creation of modern chatbots. Those examples include:

* An AI model that plays the game of Go, which was considered to be nearly impossible for computers to master, since it relies largely on intuition.
* An AI model that can accurately predict the 3D structure of proteins, which was a major open area of research for 50 years.

This last example may honestly be characterized (as of today, in 2026) as the greatest biological breakthrough ever achieved by an AI system.
In 2024, it earned its creators a Nobel Prize in Chemistry.

To understand how such AI models work, we can follow in the footsteps of early AI researchers, who took inspiration from human brain 
and how we see the world.

.. contents::
   :depth: 1
   :local:

=========================================
Inspiration for AI - human brains
=========================================

For a long time, humankind has been fascinated by questions like:

* What is intelligence?
* How do our brains work?
* Is it possible to artificially imitate the inner workings of the brain?
* What are the fundamental building blocks of the brain? 
* How do these building blocks function together to give rise to such complex phenomena as vision, smell, or logic?

Cells called **neurons** play an important role in answering all of the questions above. 
In the brain, billions of neurons form complicated networks that encode memories, 
shape personalities, drive decisions, and process the sensations of touch, taste, sight, smell, and sound 
(for a deeper overview of this topic, read more at 
`Khan Academy <https://www.khanacademy.org/science/biology/human-biology/neuron-nervous-system/a/overview-of-neuron-structure-and-function>`_).

Some interesting facts about neurons in our brains and bodies:

* An adult human brain contains approximately `80 billion neurons <https://academic.oup.com/brain/article/148/3/689/7909879?login=false>`_.
* A single neuron may be connected to 1000-10'000 other neurons.
* The `longest neuron in the human body <https://en.wikipedia.org/wiki/Sciatic_nerve>`_ can be over a meter long (from the bottom of the spine to toes). 
  However, most neurons in the brain are less than a millimeter in length.

For example, human vision is made possible by a large number of neurons working together.
Although neural networks consisting of hundreds of millions neurons are hard to study,
each individual neuron by itself is (comparatively speaking) much simpler.

.. |unicode1| image:: /images/unicode1.png
.. |unicode2| image:: /images/unicode2.png
.. |unicode3| image:: /images/unicode3.png
.. |unicode4| image:: /images/unicode4.png

In simple terms, neurons work like this:

| |unicode1| They receive inputs (chemical and electrical) from multiple sources.
| |unicode2| Those inputs are combine into a single signal.
| |unicode3| If the input signals are strong enough, an output signal is fired.
| |unicode4| The output signal reaches the next neuron (or neurons).

The following diagram shows how a neuron actually looks like.

.. image:: /images/part2/neuron.png
   :alt: A biological neuron

*A biological neuron. Source: Clker-Free-Vector-Images via Pixabay (modified).*

Scientists soon realized that while a brain with billions of neurons is bafflingly complex,
an individual neuron is surprisingly simple to describe mathematically.
Building on that idea,
`Frank Rosenblatt <https://en.wikipedia.org/wiki/Frank_Rosenblatt>`_
came up in 1957 with the idea of a `perceptron <https://www.simplilearn.com/tutorials/deep-learning-tutorial/perceptron>`_,
a simplified mathematical model of a neuron:

| |unicode1| It receives input values (positive or negative numbers).
| |unicode2| It combines those values using specific weights (this will be explained more later).
| |unicode3| It produces “1” if the combined value is positive; otherwise, the output is “0”.
| |unicode4| The output value becomes an input for the next neuron (or neurons).

The following image shows this mathematical model side by side with a biological neuron.

.. image:: /images/part2/neuron_comparison.png
   :alt: Biological neuron vs artificial neuron

*Biological neuron vs artificial neuron. Source: left - same as the previous image (modified); right - by author.*

The same basic mathematical structure for neurons powers the vast majority of neural networks used today (including LLMs). 
Taken individually, a neuron (either biological or artificial) is not particularly powerful; combine them into networks 
consisting of millions, and surprising behaviors start to emerge if they are suitably trained.

.. container:: indent-group

   **A technical remark**. *In modern neural networks, the step* |unicode3| |nbsp| *is usually done differently than in the perceptron model.
   The exact method for doing so (the activation function) differs between various AI models;
   a common example of an activation function is ReLU, which works in the following way:*

   * *If the value is positive, it is passed on as output;*
   * *If the value is negative, the output is 0.*

   *For more examples of activation functions and mathematical details about them,*
   `consult here <https://www.geeksforgeeks.org/machine-learning/activation-functions-neural-networks/>`_.

When the perceptron was invented in 1957, it attracted considerable amount of research interest. 
However, perceptrons also had their limitations. In the next section, we will see what those were
and how the science of neural networks has evolved over time.

==========================
Progress in AI research    
==========================

.. raw:: html   

   <p class="golden_heading"><span>1960s</span></p>

Early research into neural networks (until the 1960s) encountered significant challenges.
A fundamental limitation of the perceptron model was that it was a single-layer network - meaning there were no intermediate 
layers of neurons between the inputs and the output.
In 1969, a book called `Perceptrons <https://en.wikipedia.org/wiki/Perceptrons_(book)>`_ demonstrated that 
*single-layer networks are fundamentally limited* 
(`mathematical explanation <https://apxml.com/courses/introduction-to-deep-learning/chapter-1-neural-network-foundations/perceptron-limitations>`_), 
and noted that there is *no known efficient way* to train multi-layer networks.

After that, there were several periods when the interest in AI research waned considerably. Such time periods are now
called “AI winters” (`see here <https://news.sparkfun.com/7896>`_ for more exact historical background).
However, there were dedicated researchers who kept pushing the boundaries.

.. raw:: html   

   <p class="golden_heading"><span>1980s</span></p>

A major breakthrough came in the 1980s when 
`Geoffrey Hinton <https://en.wikipedia.org/wiki/Geoffrey_Hinton>`_ 
helped demonstrate how a technique called **backpropagation** (a clever mathematical way of applying corrective feedback 
to the layers *in reverse order*)
could be used to efficiently train multi-layer networks. 
Nowadays, this approach to multi-layer training is known as **deep learning**.
`Yann LeCun <https://en.wikipedia.org/wiki/Yann_LeCun>`_
then took the backpropagation algorithm and applied it to the task of 
`recognizing handwritten digits <https://en.wikipedia.org/wiki/LeNet>`_.
For this, he used a type of neural net called a **convolutional neural network (CNN)**.

Remember those concepts (*backpropagation, deep learning, CNN*) - throughout this blog post, we will come back several times 
to models based on the *CNN architecture*,
since CNN models apply to visual data, which makes them great for providing intuitively understandable examples.

After some progress had been made in the 1980s and 1990s, progress stalled again. 
Looking back, it is clear that one of the reasons was that the computers used then just did not have sufficient computational 
capabilities to train practically useful models.
AI researchers tended to focus on other types of systems, for example 
carefully hand-crafted **expert systems** which require large amounts of hand-coded expert knowledge
(`read more here <https://en.wikipedia.org/wiki/Expert_system>`_).
However, there were three notable figures - 
`Yoshua Bengio <https://en.wikipedia.org/wiki/Yoshua_Bengio>`_,
Geoffrey Hinton and Yann LeCun, who kept the flame of curiosity regarding deep learning alive 
even when other researchers moved on. 
Over the decades, they collectively supervised 50+ PhD students on various topics.

.. raw:: html   

   <p class="golden_heading"><span>2010s</span></p>

By the late 2000s, deep learning was seen by the industry mostly as a curious historical relic.
A breakthrough came from an unexpected place. A researcher named `Fei-Fei Li <https://en.wikipedia.org/wiki/Fei-Fei_Li>`_
had been working on vision models for several years and had developed
`an intuition <https://arstechnica.com/ai/2024/11/how-a-stubborn-computer-scientist-accidentally-launched-the-deep-learning-boom/>`_
that making progress would require a much larger, high-quality training dataset.
She was also inspired by an 
`estimate <http://wexler.free.fr/library/files/biederman%20%281987%29%20recognition-by-components.%20a%20theory%20of%20human%20image%20understanding.pdf>`_ 
by vision scientist Irving Biederman - that the average person 
recognizes roughly 30'000 different kinds of objects.    
With just a few colleagues, limited funding, 2 years of hard work, and a lot of ingenuity, she managed to compile a dataset of *14 million images*, 
carefully annotated into 22'000 categories, which she named **ImageNet**. She released it in 2009. To help popularize it, she also launched the 
ImageNet competition, where AI systems could compete with each other in the image classification task.

In 2010 and 2011, winners of the ImageNet competition used techniques that were only slight improvements from the state of the art 
(mostly expert systems).
In 2012, `Alex Krizhevsky <https://en.wikipedia.org/wiki/Alex_Krizhevsky>`_, 
`Ilya Sutskever <https://en.wikipedia.org/wiki/Ilya_Sutskever>`_, 
and Geoffrey Hinton won the ImageNet competition using an AI system called **AlexNet**, which was an example of
a Convolutional Neural Network (CNN) - a model architecture that had waited for its time for several decades. 
It crushed the competition with an error rate of just 15%
(winners of 2010 and 2011 had demonstrated error rates almost twice as large).
At the same time, the training time for AlexNet was *mere days* (instead of months, which would have been expected at the time). 
This event was a huge catalyst for the following boom in deep learning (and AI in general).

So, why had the time to shine now arrived for CNNs, several decades later?
First of all, the computational capability of computers had improved enormously during those decades.
Secondly, the researchers behind AlexNet managed to 
efficiently parallelize the training process using GPU chips (commonly known as “*graphics cards*”).

After the competition, many people wanted to know answers to questions such as:

* How did AlexNet manage to beat the hand-crafted expert systems by such a large margin?
* Furthermore, how can a model like CNN even succeed at such a complicated task as image classification?

Scientists demonstrated that after successful training, a CNN model has an interesting property:
as information moves through subsequent layers, 
`these layers start to represent increasingly complex concepts <https://arxiv.org/pdf/2108.00107>`_. 
Consider how a CNN model processes an image of a clownfish (below):

* earlier layers detect **edges and colors** (e.g., the edge of an orange stripe);
* following layers start to combine them into texture-like **feature groups** (e.g., an orange-white striped pattern);
* later layers assemble whole **object parts** (e.g., the fin of a clownfish);
* final layers combine the parts and their position & orientation to detect the **object class** (“a clownfish”).

Thus, the CNNs manage to utilize one of the central pillars of intelligence: representing complex relationships via a 
combination of simpler relationships. 

**A remark**. *The AlexNet model has 8 layers and approximately 650'000 neurons.*

.. image:: /images/part2/clownfish30.jpg
   :alt: A clownfish.

| *A clownfish. CNNs like AlexNet proved to be efficient at classifying such complex images.*
| *Source: Mark Rosenstein / iNaturalist*
|

..
   https://fishesofaustralia.net.au/home/species/1275

In the next section, we will look at the human visual system and how it compares to its artificial counterparts.

==================================
Human vision as a neural network
==================================

Human vision is also an example of a neural network, 
`an engineering marvel <https://pressbooks.atlanticoer-relatlantique.ca/openneuroscience/chapter/chapter-9-sensation-and-perception-the-visual-system/>`_ 
of the Mother Nature, consisting of ~10 layers of neurons and 
`4-6 billion neurons <https://stanford.edu/~wandell/data/papers/2007-Wandell-Encyclopedia.pdf>`_.

First, the light hits the cells in the eye; the raw image captured by those cells is heavily compressed (~100x) before it even leaves the eye.

.. raw:: html

   <embed>
      <details>
         <summary>Click here to read more about what happens in the eye before the information reaches the brain.</summary>
         <p>The image below shows that even the eye itself contains various neural layers,
         where each layer fulfills a highly specific and crucial function.
         The image should be read from bottom to top -
         in the bottom, there are <span class="blue-text">rods</span> and <span class="green-text">cones</span>, which respond to incoming light.
         Cones handle vision in bright daylight, while rods
         take over in low light and at night.
         After receiving the light, the signal passes through various layers of neurons (illustrated by the diagram),
         until it reaches the <em>optic nerve</em> (in the top), which takes
         the visual information to the brain for further processing.</p>
         <img alt="Neural layers in the eye" src="../../images/part2/eye-visual-system.png"><p><em>The five neural layers in the eye. Source: Open Neuroscience Initiative (modified)</em></p>
         <!-- https://pressbooks.atlanticoer-relatlantique.ca/openneuroscience/chapter/chapter-9-sensation-and-perception-the-visual-system/ -->
         <p>There are 120 million rods and 6 million cones in the human eye.
         The raw image captured by those rods and cones is heavily compressed before it ever leaves the eye.
         For example, the <em>retinal ganglion cells</em> (<span class="cyan-text">cyan</span> in the above image) act like a biological image compression algorithm.</p>
         <p>The visual information travels via the optic nerve to the brain.
         The optic nerve consists of roughly 1.2 million nerve fibers - you can think of it as a 1.2 megapixel cable carrying data
         from your eye to your brain.
         Yet, human vision feels like a crisp, high-definition panorama rather than a blurry snapshot. How is that possible?
         The secret is that your eyes are constantly making tiny, rapid micro-movements, and your brain seamlessly stitches  
         those samples together.
         Furthermore, your eye's sharpest focus is restricted to a tiny central spot; if your entire field of vision had that same high-density
         packing of photoreceptors, your eye would effectively capture a 
         <a class="reference external" href="https://clippingexpertasia.com/blog/human-eye-resolution-explained-megapixels-fps-vision">576 megapixel image</a>.</p>
      </details>
   </embed>

After that, the information is sent via the optic nerve to the brain - where a chain 
of neural layers gradually turns raw signals into meaning. This follows a pattern we already observed with CNNs like AlexNet:

* Layer 1: organizes **visual information**; 
* Layer 2: detects **low-level features**: orientation, edges, and lines;
* Layer 3: combines simple edges into **basic shapes** and textures;
* Layer 4: processes **complex shapes** and geometric forms;
* Layer 5: detects **whole objects**, faces, and abstract concepts, e.g., recognizing a dog, a car, or a number.

.. raw:: html

   <embed>
      <details>
         <summary>Click here for technical information and clarifications about those layers.</summary>
         <ul class="simple">
         <li><p>Layer 1: <em>LGN layer</em></p></li>
         <li><p>Layer 2: <em>V1 layer</em></p></li>
         <li><p>Layer 3: <em>V2 layer</em></p></li>
         <li><p>Layer 4: <em>V4 layer</em></p></li>
         <li><p>Layer 5: <em>IT cortex</em> (this might technically be considered to be 2 layers)</p></li>
         </ul>
         <p>For more detailed overview of the various layers and their functions, see
         <a class="reference external" href="https://people.csail.mit.edu/pulkitag/data/cnn_mimics_brain.pdf">here</a>
         and <a class="reference external" href="https://en.wikipedia.org/wiki/Visual_system#System_overview">here</a>.</p>
         <p style="font-size: 0.8em;">Disclaimer for biologists: since I am not a neuroscientist, the above description may contain oversimplifications or errors. 
         However, the general principle should still be correct and serves to illustrate that subsequent layers represent increasingly
         complex patterns. The full description of how the visual cortex works
         also involves looping effects, complex time-dependent processes, and some layers fulfilling multiple functions; my description
         is a simplification of a complex process. I also glossed over layers of V3, V5, and V6, since they primarily handle motion and spatial
         processing, whereas our focus here is on what happens when a person views static images.</p>
      </details>
   </embed>

Having completed the tour to the human brain and neural networks, lets now consider what has narrow AI given us so far.

=========================================
What has narrow AI given us?
=========================================

After AlexNet was released in 2012, the field of deep learning experienced an avalanche of renewed interest. 
Progress was made (using various deep learning techniques) in areas such as speech recognition, image generation, 
image classification, and machine translation. 

One of the major sources for innovation in that time period was a company called DeepMind 
(founded in 2010 by `Demis Hassabis <https://en.wikipedia.org/wiki/Demis_Hassabis>`_, 
`Shane Legg <https://en.wikipedia.org/wiki/Shane_Legg>`_, 
and `Mustafa Suleyman <https://en.wikipedia.org/wiki/Mustafa_Suleyman>`_;
acquired by Google in 2014). 
I would like to mention 3 areas where they successfully applied deep learning methods.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Playing 1980s computer games
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When DeepMind was founded, Demis Hassabis looked for ways of expanding the technique of deep learning to a wider array of contexts.
For this, computer games proved to be a useful medium.

In 2014, DeepMind 
`published research <https://deepmind.google/blog/deep-reinforcement-learning/>`_
about a model (**DQN** - “deep Q-learning”) that could learn to play a wide range of classical 1980s computer games 
(such as Pong, Breakout or Space Invaders) without having any prior description about how those games work.
Instead, they used deep learning methods, letting the model learn by trying to play the games -
providing the game's screen as an input (and the game's score) to the model at every frame.
Model could only interact with the game by choosing which keys to press.

Initially, the model starts out by “pressing” random keys at times. Throughout the training, models
accidentally stumble on tactics which increase the chances of achieving a high score and the corresponding weights in the network
get **reinforced**.
In machine learning, this is called **reinforcement learning** - the network takes actions and is scored based on the result
(the score, in this case). 

This is a crucial point that distinguishes it from learning that relies on pre-defined ground truth - which is called **supervised learning**.
The model AlexNet, which we considered above, is an example of supervised learning. 
Using supervised learning in the context of Atari games would be impossible - it would mean that humans would have to manually
judge a large portion of *all possible game states*. In that sense, reinforcement learning is much more flexible - it just requires
a well-defined goal (like the game's score) that can be optimized.

This also means that in the case of reinforcement learning, the model might find solutions that humans did not anticipate or 
were not aware of. Here is a video of how this happened in the game of Breakout - model discovered a
`nice strategy <https://www.youtube.com/watch?v=TmPfTpjtdgg>`_
that the team in DeepMind had not been aware of.

~~~~~~~~~~~~~~~~~~~~~~~~
AlphaGo
~~~~~~~~~~~~~~~~~~~~~~~~

After the 
`dramatic chess matches <https://en.wikipedia.org/wiki/Deep_Blue_versus_Garry_Kasparov>`_
between 
`Garry Kasparov <https://en.wikipedia.org/wiki/Garry_Kasparov>`_
and a computer algorithm named Deep Blue (developed by IBM) in 1996 and 1997, 
chess engines continued to improve. Chess players slowly came to accept that machines are and will remain superior to human players.
The game of Go, however, was a different story - until 2015, the strongest computer programs played at intermediate level at best.
The board size is huge (19x19) and the number of possible games is staggering (that number has 173 digits). The difference with chess is 
that it is much harder to assess a position and say who is in the lead; the advantages become clear only in the end-game, where 
the score is solidified. Playing the game requires relying significantly more on one's intuition and experience.

DeepMind 
`developed AlphaGo <https://research.google/blog/alphago-mastering-the-ancient-game-of-go-with-machine-learning/>`_
using a combination of machine learning and tree search techniques, combined with extensive training, 
both from human and computer play. It is fascinating that the models that they trained for playing Go were CNNs -
the same architecture that AlexNet used. However, this time the inputs to the models were states of Go games, not images.

In order to not make this post any longer than strictly necessary, I leave the choice to you - 
feel free to read the technical details of how AlphaGo works at a technical level, or skip it.

.. raw:: html

   <embed>
      <details>
         <summary>Click here to read how Deepmind trained two CNN models for playing Go.</summary>
         <p>DeepMind trained two CNN models for playing Go. 
         The first neural network, the <strong>policy network</strong>, predicts the next move, and is used to narrow the search 
         to consider only the moves most likely to lead to a win. The second neural network, the <strong>value network</strong>, is 
         then used to reduce the depth of the search tree - estimating
         the winner in each position instead of searching all the way to the end of the game.</p>
         <p>They started by training the policy network, which predicts the next move.
         It was initially trained by using <em>supervised learning</em> on 30 million moves from games played by human experts,
         until it could predict the human move ~57% of the time.
         After that, the policy network was improved by reinforcement learning - AlphaGo played thousands of games with itself
         and used the game's final result (win or loss) as the <em>goal function</em> to reinforce the weights behind the strategies that
         consistently lead to winning.</p>
         <p>This policy network was then used to train a <em>value network</em> via reinforcement learning and self-play.
         The obtained value networks were able to evaluate any Go position and estimate the eventual winner with high reliability -
         a problem so hard it was previously
         <a class="reference external" href="https://www.sciencedirect.com/science/article/pii/S0004370201001217">believed to be impossible to be solved by a computer</a>.
         For a more in-depth description, I recommend to read either their
         <a class="reference external" href="https://research.google/blog/alphago-mastering-the-ancient-game-of-go-with-machine-learning/">blog post</a> or
         <a class="reference external" href="http://www.nature.com/nature/journal/v529/n7587/full/nature16961.html">paper in Nature</a>.</p>
      </details>
   </embed>

In 2016, AlphaGo played a match against 
`Lee Sedol <https://en.wikipedia.org/wiki/Lee_Sedol>`_, 
one of the best Go players in the world - and won 4:1.
There is an `excellent movie <https://www.youtube.com/watch?v=WXuK6gekU1Y>`_ on YouTube which captures the dramatic events and the effect it
had on how Go is played. 
It also gives some nice visual explanations of the technology behind the breakthrough.

~~~~~~~~~~~~~~~~~~~~~~~~
AlphaFold
~~~~~~~~~~~~~~~~~~~~~~~~

In recent years, leaders of frontier labs have talked a lot about how LLMs could cure cancer in the future. In a longer time span, this may be true;
but in a shorter time span one has to keep in mind that although AI can help with suggesting new drug candidates or biological experiments,
some of the steps can not be so easily side-stepped, like clinical testing and obtaining regulatory approval for drugs.

At the same time, we already have one incredible biological breakthrough from narrow AI in an area that had seen 
only limited progress in 50 years - protein folding.
The problem's statement sounds innocent enough: given a protein, what 3D shape does this protein molecule take? 
Proteins consist of 22 different amino acids; those can be thought of as “universal LEGO bricks” that the body uses for various purposes.
The role of the proteins is largely determined by the 3D shape that they take (which in turn is determined by which amino acids repel and attract each
other). Here are some examples for illustrative purposes:

* keratin, *long rod-like shape* - important component of hair;
* collagen, *long triple helix shape* - gives strength to bones, tendons, and ligaments;
* hemoglobin (a protein that additionally contains iron), *a basket-like shape* - transports oxygen into cells;
* antibodies (immunoglobulin), *Y-shape* - each antibody attaches to a different target (e.g., a microbe or an infected cell) so that the 
  immune system knows to attack that target.

.. image:: /images/part2/4proteins70.png
   :alt: 4 proteins (keratin, collagen, hemoglobin, antibodies)

*3D structures of*
`keratin <https://www.rcsb.org/structure/6EC0>`_, 
`collagen <https://www.rcsb.org/structure/1CAG>`_, 
`hemoglobin <https://www.rcsb.org/structure/2HHB>`_, and 
`immunoglobulin <https://www.rcsb.org/structure/1IGT>`_.
*Source: RCSB Protein Data Bank* 

Protein folding was an active research area since 1971, and by end of 2022, 
`scientists had identified 3D shapes for 200 thousand proteins <https://www.rcsb.org/news/639b9e337f8444f313d20414>`_.
Previously, it could take a student their whole PhD study to determine the 3D structure of a *single protein*.
In 2018, DeepMind introduced a specialized deep learning model called 
`AlphaFold <https://deepmind.google/blog/alphafold-using-ai-for-scientific-discovery/>`_
for the protein folding problem, and it turned out to be hugely successful.
AlphaFold predicts the 3D structure that the protein takes, which can then be verified both mathematically and by physical 
observation. Throughout the years, the precision of their AI models continued to improve.
By 2022, they had achieved a milestone - they had mapped the 3D shape of *200 million* proteins, virtually 
`every protein known to exist in nature <https://deepmind.google/blog/alphafold-reveals-the-structure-of-the-protein-universe/>`_.
They had taken what took people years and tens of thousands of dollars via experimental methods, 
and turned it into something that the AI could do in seconds for a negligible cost.

For this achievement, Demis Hassabis and 
`John Jumper <https://en.wikipedia.org/wiki/John_M._Jumper>`_
were awarded the 
`Nobel Prize in Chemistry for AlphaFold <https://www.nobelprize.org/prizes/chemistry/2024/summary/>`_ in October 2024.

There is an excellent `video overview from Veritaserium channel <https://www.youtube.com/watch?v=P_fHJIYENdI>`_ about AlphaFold.
Alternatively, one can read technical details from 
`DeepMind blog <https://deepmind.google/blog/alphafold-using-ai-for-scientific-discovery/>`_.

==============
Conclusion
==============

The main takeaways I want to leave to you, the reader:

* Although AI systems have been originally been built on ideas borrowed from human brains, they are still very much different. And it is not 
  necessary for AI systems to blindly imitate human brains.
* There exists a large variety of different AI systems, both narrow and general-purpose. Being able to distinguish between them is a starting point for 
  any public discussion about both the benefits and risks.
* AI models are not magic - by learning the basic principles that they operate on, it is possible to have much more meaningful and deeper 
  conversations. This is also why it is crucial for politicians and lawmakers to educate themselves about the basic principles.

Although we covered a lot of ground in this post, this overview really just scratches the surface of all the research done over the decades
into various AI systems. In the next blog post, we will look into a crucial question: “*How does the learning process work for AI models?*”

------------

.. raw:: html

   <p style="margin-bottom: 0.5rem; text-indent: 1rem">Recognizing their contribution to the field of AI, Yoshua Bengio, Geoffrey Hinton and Yann LeCun 
   were awarded the
   <a class="reference external" href="https://awards.acm.org/about/2018-turing">2018 Turing Award</a>
   for:</p>
   <blockquote cite="https://awards.acm.org/about/2018-turing" style="margin-top: 0px;">
      <p>&nbsp; “conceptual and engineering breakthroughs that have made deep neural networks a critical component of computing.”</p>      
   </blockquote>

------------

.. raw:: html

   <embed>
      <div class="ai-disclaimer">
      <b>Disclaimer of AI usage</b>: 
      <ul><li>AI was used to find additional sources for this post; all sources were manually verified before citing.</li> 
      <li>AI was used to simplify some of the more complex & technical concepts (e.g. regarding human vision).</li>
      <li>AI was used in the final proof-reading process for pointing out improvement possibilities, but not for re-writing text.</li>
      <li>AI was NOT used to generate or propose text directly.</li></ul>
      Total contribution of AI in terms of effort during the process: 5-10%
      </div>
   </embed>

