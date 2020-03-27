**Note: this document was written on 2019-12-01 (close to the very beginning of the project), so some motivations and methodologies may be outdated.**

# Introducing the PendulumProject

## Introduction

The PendulumProject is an initiative to build, in the form of a computer software, a sociological simulator that can be used to model anything involving the effects of human interactions, principles, beliefs, and cultures over a period of time. Its working mechanisms will involve considerations ranging from the decision-making of a single individual in response to a single event, to the motivation, formation, and propagation of cultural and political ideologies.

Eventually, due to the expected flexibility of this simulator, it can be used, or at least modded, to model phenomena in not just sociology, but also related fields such as politics or psychology. It can also be used to model fictional civilizations and societies, such as those in Dystopian fictions or Science fictions.

## Mission

To revolutionize research methodologies in Sociology and related fields.

# Project Plans and Details

## Planned Features

### Persons

A Person object is the most basic unit of the Society object, and is the primary agent of decision-making and event initiation. A person has traits, beliefs, and information, which affect the decisions he or she make.

### Events

Events are the primary forces altering social dynamics, personal traits, and beliefs. Events can also cause the formation or propagation of ideologies and cultures. Events have participants, participant roles and observers.

### Decision-making

Individuals sometimes make decisions either in response to an event or spontaneously. These decisions can sometimes cause new events to occur. Decision-making is affected by traits, information, and beliefs.

### Personalities and Traits

The personalities and traits of a person affects in mostly emotional aspects to how a person makes decisions. Some traits and be altered and change over time, but some are persistent.

### Information

Information, possibly one of the most complex elements of this simulator, is crucial in the decision-making process of a Person. One thing worth pointing out is that knowing that something exists is also an information.

### Social network

The simulator considers not just the Persons' own data and traits, but also information on the interactions between pairs of Persons, including information such as social distance and attitude. These will affect social decisions.

### Concepts

In order for a person to "behave in an honorable manner", "behave like a man", or "behave like a woman", he first need to have a concept of "honor" or "gender roles". Hence, the formulation, spread, and learning of concepts such as these are pre-requisites to the formulation of ideologies and beliefs that involve them, as well as to the acquisition of Information that involve them.

Concepts can also be referred to as "constructs".

### Ideologies, Doctrines, Cultures, and Beliefs

Ideologies govern the ways that the society should treat the Groups and Persons in the society, as well as how Groups should treat their members.

Doctrines are methodological aspects of a person's decision-making model. For example, "risk-taking", "avoid repeating mistakes", and "allying people similar to oneself" are doctrines.

Cultures are the value systems of a person's decision-making model. For example, "filial piety", "gender equality", and "utilitarianism" are cultures.

When cultures become incorporated into a person's decision-making model, they are known as beliefs.

Ideologies, doctrines, and cultures can all be spread, and they can all undergo gradual modifications due to the society's perceptions of them. It is possible for one culture to branch out many variations, which each variation dominating some parts of the society but not others.

### Groups

Groups are social structures formed by a group of individuals. Different groups have different purposes, functional mechanisms, rules, and cultures."Neighborhood", "school", "clique", "church", "party", and "romantic relationship" are examples of groups.

Groups have members and member roles. They may also have predecessors (which are defunct), successors (if they are defunct), as well as supergroups and subgroups.

### Group Cultures and Rules

Group cultures refer to cultures that persist and are associated specifically with the group. They affect how a group behaves as a whole, as well as how it treats its members.

Rules detail what a group does on a usual basis. For example, "outing", "congregating", "gang fight" and "voting" are rules. They result in corresponding events. There are also passive rules detailing how a group should respond to events.

### Considerations

Considerations, simply put, detail what aspects of the society the simulator should consider. This avoids awkward situations like one where you are just trying to observe how a group of friends interact, when all of a sudden, out of nowhere, someone in the simulator coups the society's government and installs a totalitarian regime.

### Metaphysics

I am not entirely certain whether it is realistic to implement this. It is best if we are able to, but it can be quite work-intensive. It should perhaps be left to a later stage of development.

Metaphysical rules are rules detailing the nature of the reality that the society presides in. For example, "Objective reality", "Subjective reality", and "Multiple timelines" are metaphysical rules.

## Principles and Objectives

### Precision

The project must involve an accurate understanding of the fundamentals of the society's working mechanisms, rather than simply imitating the trends that result from these mechanisms.

### Bottom-up Approach

Class design is prioritized over run-time evaluation, and the most fundamental and microscopic features (such as decision-making and culture) are designed first.

### Very Large Scope

This project is meant to incorporate as much of a scope as possible, from the factors of decision-making to the rise and falls of political regimes and societal cultures. The project may eventually also involve psychology, religion, gender studies, fictional worlds, and non-human civilizations.

### Flexibility and Moddability

In order to expand the scope as far as possible, making mods to add in contents needs to be easy. Preferably, the simulator should also be able to create objects with new behaviors in run-time (as opposed to creating a large number of sub-classes in the package). This is to simulate not just the spread of cultures and ideologies, but also the formulation of them.

## Relations with Other Major Fields

Other than Computer Science and Sociology, the PendulumProject has been observed to have potential influences from or on the following fields:

### Philosophy

Object-Oriented Programming can be, rather accurately, referred to as "Applied Metaphysics". In doing class design, every programmer has applied Metaphysics extensively, even if they do not know what Metaphysics is. 

In order to accomplish the objectives mentioned previously, the developers must be able to understand how some properties relate with others, and how to program in a way that is structurally sound.

Social and political philosophies are extensively involved in the crafting of this simulator.

### History and Current Affairs

The development of the simulator will necessarily draw inferences from trends in past societies and regimes, as well as possibly some of the ongoing trends. Having a lot of personal experience related to social dynamics would also help.

### Biology

Decision-making is a challenging thing to program, as it has to consider a lot of things - traits, beliefs, information, etc - simultaneously. A model based on cell biology can potentially resolve these complexities. We can model persistent traits and beliefs as DNAs, temporary ones as RNAs, and decision-making factors as proteins.

### Artificial Intelligence

This project may give birth to new models of decision-making that are more human-like and less obsessively focused on single objectives. This could potentially avoid doomsday scenarios involving Artificial Super-intelligence.

### Other Fields

There are many other fields that this project can, sometimes unexpectedly, link to. This is why I hope to get a team containing various talents. The members do not all have to be programmers.
