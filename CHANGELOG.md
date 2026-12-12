# Changelog

## [0.3.1] - 2026-12-12

### Added

- Python 3.15 is listed as a supported version and tested

- ``Prompt.time()`` prompts for a time in a given ``strptime`` format and returns a ``datetime.time`` (timezone-aware if the format includes ``%z``), with optional ``default``, ``commands`` and ``accept_empty``

- ``TimeValidator`` checks that input is a valid time in a given ``strptime`` format. It accepts the empty string unless ``accept_empty=False``

### Fixed

- Validation error messages were interpreted as Rich markup, so a message containing square brackets could lose text or raise ``MarkupError``; they are now shown as written

- ``Prompt.date()`` applied ``transform`` to the displayed ``default``, so month and day names were shown in upper case; it is now shown exactly as formatted

- ``Prompt.date()`` re-parsed the displayed ``default`` when Enter was pressed, so parts not covered by ``format`` could change (such as the century with ``%y``); it now returns the ``default`` passed in

- ``DateValidator`` (and so ``Prompt.date()``) rejected all input if ``format`` was invalid; it now raises ``ValueError`` when created

## [0.3.0] - 2026-10-18

### Added

- ``Prompt.password()`` prompts for a password, with options to show the input, toggle visibility with ``V`` (at the confirmation prompt too) and confirm the password. Empty passwords are rejected unless ``accept_empty`` is set, and ``validators`` can be supplied (they are run on the first entry only)

- ``PasswordRulesValidator`` checks minimum length and the presence of lowercase, uppercase, digit and symbol characters (Unicode-aware for letters and symbols). It accepts the empty string unless ``accept_empty=False``

### Changed

- Docstrings converted from reST field lists to Google style (rendered via ``sphinx.ext.napoleon``)
- Documentation expanded: the usage guide now covers defaults, commands, case transforms, Rich markup and custom validators, and docstrings describe return types, validator edge cases and the ``choice``/``date`` prompt text

### Fixed

- ``Prompt.integer()`` returned a string instead of an int for input such as ``3.0`` or ``1e3``
- ``FloatValidator`` (and so ``Prompt.float()``) accepted ``nan`` and ``inf``
- ``IntegerValidator`` lost precision on integers larger than 2^53, so out-of-range values could pass and very long integers were rejected
- ``Unique`` wrongly rejected input containing characters such as ``ﬁ`` or ``ß`` whose case-folded form is more than one character
- ``Prompt.prompt()`` returned ``default`` without applying ``transform``, unlike typed input and commands
- ``Prompt.string_list()`` returned the default without applying ``transform``
- ``Prompt.integer()`` and ``Prompt.float()`` returned a ``default`` outside ``min``/``max``; they now raise ``ValueError``
- ``Prompt.options()`` interpreted option descriptions as Rich markup, so text in square brackets disappeared and ``[/]`` raised ``MarkupError``
- The custom validator example in the usage guide raised ``ValueError`` for input such as ``7.0`` or an empty string
- Package metadata listed Python 3.9–3.11 classifiers although ``requires-python`` is ``>=3.12``

## [0.2.0] - 2026-05-02

### Changed

- Added default parameters to all ``Prompt`` methods

## [0.1.0] - 2025-03-13

_Initial release._

[0.3.1]: https://github.com/fourtreestech/promptpy/releases/tag/v0.3.1

[0.3.0]: https://github.com/fourtreestech/promptpy/releases/tag/v0.3.0

[0.2.0]: https://github.com/fourtreestech/promptpy/releases/tag/v0.2.0

[0.1.0]: https://github.com/fourtreestech/promptpy/releases/tag/v0.1.0
