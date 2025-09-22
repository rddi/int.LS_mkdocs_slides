
# What is a docstring?

Form the Python Enhancement Proposal number 257, a.k.a PEP 257:

"A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the __doc__ special attribute of that object."

also, form the same PEP:

String literals occurring elsewhere in Python code may also act as documentation. They are not recognized by the Python bytecode compiler and are not accessible as runtime object attributes (i.e. not assigned to __doc__), but two types of extra docstrings may be extracted by software tools:

    1. String literals occurring immediately after a simple assignment at the top level of a module, 
    class, or __init__ method are called “attribute docstrings”.
    2. String literals occurring immediately after another docstring are called "additional docstrings".

## one-line docstrings
There are one-line docstrings:

```python
def kos_root():
    """Return the pathname of the KOS root directory."""
    global _kos_root
    if _kos_root: return _kos_root
    ...
```
* Triple quotes are used even though the string fits on one line. This makes it easy to later expand it.
* The closing quotes are on the same line as the opening quotes. This looks better for one-liners.
* There’s no blank line either before or after the docstring.
* The docstring is a phrase ending in a period. It prescribes the function or method’s effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname …".
* The one-line docstring should NOT be a "signature" reiterating the function/method parameters (which can be obtained by introspection). Don't do:

```python
def function(a, b):
    """function(a, b) -> list"""
```

## Multi-line Docstrings

Multi-line docstrings consist of a summary line just like a one-line docstring, followed by a blank line, followed by a more elaborate description. The summary line may be used by automatic indexing tools; it is important that it fits on one line and is separated from the rest of the docstring by a blank line. The summary line may be on the same line as the opening quotes or on the next line. The entire docstring is indented the same as the quotes at its first line.

```python
def complex(real=0.0, imag=0.0):
    """Form a complex number.

    Keyword arguments:
    real -- the real part (default 0.0)
    imag -- the imaginary part (default 0.0)
    """
    if imag == 0.0 and real == 0.0:
        return complex_zero
    ...
```

TLDR, in the PEP it shows with more details how to proper format a multi-line docstring, but most important it is stated in these two paragraph:

-> "The docstring for a function or method should summarize its behavior and document its arguments, return value(s), side effects, exceptions raised, and restrictions on when it can be called (all if applicable). Optional arguments should be indicated. It should be documented whether keyword arguments are part of the interface."

-> "The docstring for a class should summarize its behavior and list the public methods and instance variables. If the class is intended to be subclassed, and has an additional interface for subclasses, this interface should be listed separately (in the docstring)."

These two paragraphs gives us the basic recipe to build useful docstring for our beutiful documentation page (MDPGA - Make Documentation Great Again!!!).

<details><summary>multi-line docstring for a function</summary>

```python
def get_harry_potter_book(publication_year, title):
    """
    Retrieve a Harry Potter book by its publication year and name.

    Parameters:
    publication_year (int): The year the book was published.
    title (str): The title of the book.

    Returns:
    str: A sentence describing the book and its publication year.
    """
    return f"The book {title!r} was published in the year {publication_year}."
```

</details>


<details><summary>multi-line docstring for a class</summary>
```python
class Potion:
    """
    Represents a magical potion composed of various ingredients.

    Attributes
    ----------
    name : str
        The name of the potion.
    ingredients : list of str
        A list of ingredients used in the potion.
    potency : int
        The strength level of the potion.

    Methods
    -------
    brew():
        Completes the potion and sets its potency.
    describe():
        Returns a human-readable summary of the potion.
    """

    def __init__(self, name, ingredients):
        self.name = name
        self.ingredients = ingredients
        self.potency = 0

    def brew(self):
        """Simulate brewing the potion by calculating potency."""
        self.potency = len(self.ingredients) * 10

    def describe(self):
        """Return a string describing the potion and its strength."""
        return f"{self.name} (Potency: {self.potency})"
```

</details>


