# Documentation Tool Sphinx
It was originally created for the Python documentation, and it has excellent facilities for the documentation of software projects in a range of languages. Of course, this site is also created from reStructuredText sources using Sphinx! The following features should be highlighted:
### •	Output formats: HTML (including Windows HTML Help), LaTeX (for printable PDF versions), ePub, Texinfo, manual pages, plain text
### •	Extensive cross-references: semantic markup and automatic links for functions, classes, citations, glossary terms and similar pieces of information
### •	Hierarchical structure: easy definition of a document tree, with automatic links to siblings, parents and children
### •	Automatic indices: general index as well as a language-specific module indices
### •	Code handling: automatic highlighting using the Pygments highlighter
### •	Extensions: automatic testing of code snippets, inclusion of docstrings from Python modules (API docs) etc. 
### •	Contributed extensions: more than 50 extensions contributed by users in a second repository; most of them installable from PyPI


## Getting Started
Once Sphinx is installed, we can proceed with setting up our first Sphinx project. To ease the process of getting started, Sphinx provides a tool, sphinx-quickstart, which will generate a documentation source directory and populate it with some defaults. We’re going to use the sphinx-quickstart tool here, though its use is by no means necessary.
Setting up the documentation sources
The root directory of a Sphinx collection of reStructuredText document sources is called the source directory. This directory also contains the Sphinx configuration file conf.py, where we can configure all aspects of how Sphinx reads our sources and builds our documentation. 1
Sphinx comes with a script called sphinx-quickstart that sets up a source directory and creates a default conf.py with the most useful configuration values from a few questions it asks. To use this, we run:
$ sphinx-quickstart
We answer each question asked. Then say “yes” to the autodoc extension, as we will use this later.
There is also an automatic “API documentation” generator called sphinx-apidoc; see sphinx-apidoc for details.
Defining document structure
Let’s assume we’ve run sphinx-quickstart. It created a source directory with conf.py and a master document, index.rst (if we accepted the defaults). The main function of the master document is to serve as a welcome page, and to contain the root of the “table of contents tree” (or toctree). This is one of the main things that Sphinx adds to reStructuredText, a way to connect multiple files to a single hierarchy of documents.


The toctree directive initially is empty, and looks like so:
### .. toctree::
   :maxdepth: 2
We add documents listing them in the content of the directive:
### .. toctree::
   :maxdepth: 2

   usage/installation
   usage/quickstart
   ...
This is exactly how the toctree for this documentation looks. The documents to include are given as document names, which in short means that we leave off the file name extension and use forward slashes (/) as directory separators.
We can now create the files we listed in the toctree and add content, and their section titles will be inserted (up to the maxdepth level) at the place where the toctree directive is placed. Also, Sphinx now knows about the order and hierarchy of our documents. (They may contain toctree directives themselves, which means we can create deeply nested hierarchies if necessary.)
## Adding content
In Sphinx source files, we can use most features of standard reStructuredText. There are also several features added by Sphinx. For example, we can add cross-file references in a portable way (which works for all output types) using the ref role.
For an example, if we are viewing the HTML version, we can look at the source for this document – use the “Show Source” link in the sidebar.
Todo
Update the below link when we add new guides on these.
## Running the build
Now that we have added some files and content, let’s make a first build of the docs. A build is started with the sphinx-## build program:
$ sphinx-build -b html sourcedir builddir
where sourcedir is the source directory, and builddir is the directory in which we want to place the built documentation. The -b option selects a builder; in this example Sphinx will build HTML files.
However, sphinx-quickstart script creates a Makefile and a make.bat which make life even easier for us. These can be executed by running make with the name of the builder. For example.
$ make html
This will build HTML docs in the build directory we chose. Execute make without an argument to see which targets are available.
How to generate PDF documents?
make latexpdf runs the LaTeX builder and readily invokes the pdfTeX toolchain for us.
Todo
Move this whole section into a guide on rST or directives
## Documenting objects
One of Sphinx’s main objectives is easy documentation of objects (in a very general sense) in any domain. A domain is a collection of object types that belong together, complete with markup to create and reference descriptions of these objects.
The most prominent domain is the Python domain. For example, to document Python’s built-in function enumerate(), we would add this to one of our source files.
### .. py:function:: enumerate(sequence[, start=0])

   Return an iterator that yields tuples of an index and an item of the
   *sequence*. (And so on.)
This is rendered like this:
enumerate(sequence[, start=0])
Return an iterator that yields tuples of an index and an item of the sequence. (And so on.)
The argument of the directive is the signature of the object we describe, the content is the documentation for it. Multiple signatures can be given, each in its own line.
The Python domain also happens to be the default domain, so we don’t need to prefix the markup with the domain name.
.. function:: enumerate(sequence[, start=0])

   ...
does the same job if we keep the default setting for the default domain.
There are several more directives for documenting other types of Python objects, for example py:class or py:method. There is also a cross-referencing role for each of these object types. This markup will create a link to the documentation of enumerate().
The :py:func:`enumerate` function can be used for ...
And here is the proof: A link to enumerate().
Again, the py: can be left out if the Python domain is the default one. It doesn’t matter which file contains the actual documentation for enumerate(); Sphinx will find it and create a link to it.
Each domain will have special rules for how the signatures can look like, and make the formatted output look pretty, or add specific features like links to parameter types, e.g. in the C/C++ domains.
Basic configuration
Earlier we mentioned that the conf.py file controls how Sphinx processes our documents. In that file, which is executed as a Python source file, we assign configuration values. For advanced users: since it is executed by Sphinx, we can do non-trivial tasks in it, like extending sys.path or importing a module to find out the version we are documenting.
The config values that we probably want to change are already put into the conf.py by sphinx-quickstart and initially commented out (with standard Python syntax: a # comments the rest of the line). To change the default value, remove the hash sign and modify the value. To customize a config value that is not automatically added by sphinx-quickstart, just add an additional assignment.
Keep in mind that the file uses Python syntax for strings, numbers, lists and so on. The file is saved in UTF-8 by default, as indicated by the encoding declaration in the first line. If we use non-ASCII characters in any string value, we need to use Python Unicode strings (like project = u'Exposé').
Todo
Move this entire doc to a different section
Autodoc
When documenting Python code, it is common to put a lot of documentation in the source files, in documentation strings. Sphinx supports the inclusion of docstrings from our modules with an extension (an extension is a Python module that provides additional features for Sphinx projects) called autodoc.
In order to use autodoc, we need to activate it in conf.py by putting the string 'sphinx.ext.autodoc' into the list assigned to the extensions config value. Then, we have a few additional directives at our disposal.
For example, to document the function io.open(), reading its signature and docstring from the source file, we’d write this:
.. autofunction:: io.open
We can also document whole classes or even modules automatically, using member options for the auto directives, like
.. automodule:: io
   :members:
autodoc needs to import our modules in order to extract the docstrings. Therefore, we must add the appropriate path to sys.path in our conf.py.
Warning
autodoc imports the modules to be documented. If any modules have side effects on import, these will be executed by autodoc when sphinx-build is run.
If we document scripts (as opposed to library modules), make sure their main routine is protected by a if __name__ == '__main__' condition.
Todo
Move this doc to another section
Intersphinx
Many Sphinx documents including the Python documentation are published on the Internet. When we want to make links to such documents from our documentation, we can do it with sphinx.ext.intersphinx.
In order to use intersphinx, we need to activate it in conf.py by putting the string 'sphinx.ext.intersphinx' into the extensions list and set up the intersphinx_mapping config value.
For example, to link to io.open() in the Python library manual, we need to setup our intersphinx_mapping like:
intersphinx_mapping = {'python': ('https://docs.python.org/3', None)}
And now, we can write a cross-reference like :py:func:`io.open`. Any cross-reference that has no matching target in the current documentation set, will be looked up in the documentation sets configured in intersphinx_mapping (this needs access to the URL in order to download the list of valid targets). Intersphinx also works for some other domain’s roles including :ref:, however it doesn’t work for :doc: as that is non-domain role.

