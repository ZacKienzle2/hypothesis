RELEASE_TYPE: patch

This patch fixes four cases where :ref:`the Ghostwriter <ghostwriter>` wrote
tests that could not run, or raised while writing them:

- On Python 3.14, the repr of :func:`~hypothesis.strategies.from_type` for a
  union such as ``MyClass | None`` no longer gains a spurious ``typing.`` prefix.
- Class methods, such as ``st.text().map(MyClass.parse)``, are now shown with
  their class name.
- Tests for collections of values which cannot be hashed, such as
  ``Iterable[tuple[list[int]]]``, no longer raise an error.
- Functions with a :class:`~python:typing.TypedDict` argument no longer raise
  ``TypeError``, which came from the unhashable dict passed to
  :func:`~hypothesis.strategies.fixed_dictionaries`.

Thanks to ZacKienzle2 for this fix!
