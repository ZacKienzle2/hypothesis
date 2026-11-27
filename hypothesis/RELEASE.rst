RELEASE_TYPE: patch

:ref:`The Ghostwriter <ghostwriter>` no longer raises ``TypeError`` when it
writes a test for a function with a :class:`~python:typing.TypedDict` argument,
whose strategy passes an unhashable dict to
:func:`~hypothesis.strategies.fixed_dictionaries`.
