The need for this class arises from our work representing demographic information in Continuity of Care Documents. Preferred language is a field. More details are in the following slides: http://ncor.buffalo.edu/2015/CTSO/Hogan.pptx

The proposal here is to introduce directive information entities (DIEs) for languages, e.g., 'English Directive Information Entity'. These DIEs are concretized by languages as a disposition.The slides refer to MF_00000022, but this has been removed from the Mental Functioning Ontology. https://github.com/jannahastings/mental-functioning-ontology/commit/6a1231b8d973c59cb6189a6d6750632c70fdcf95

The Mental Health Functioning Ontology has a class with the label 'language' that are subclasses of dispositions, but this refers to human spoken language. ISO-639 was initially developed to describe literature, so way may consider creating a new class to allign ISO language codes. If we do not represent ISO codes for language in terms of MF's class for language, language DIEs could still be concretized by MFs. 

**Ontological considerations for modelling language**
(1) ‘Language’ is ambiguous between 
     (a) the capacity for communicating with language, (disposition)
     (b) a specific language such as English (which we propose modeling as a directive information entity)
'Person A speaks English' entails that Person A has a disposition to communicate with language (any language) and also that they have a disposition to communicate with speech, written language, or other signs that concretize an English DIE.

(2) Is ‘English DIE’ an individual or a class?
     (a) How should we model dialects?

**Some proposed necessary conditions for preferred languages**
A Patient whose preferred language is English
Subclass Of: member of the population that is a bearer of a language disposition that concretizes an/the English DIE.

Person 2 speaks English. ‘English DIE’ ‘is concretized by’ some (language and ‘inheres in at all times’ some population and (‘has continuant part at all times’ (‘Person 2’ ‘is a’  (human being))))

