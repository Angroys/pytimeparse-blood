# pytimeparse-blood: a port of the Python library pytimeparse in Blood

pytimeparse-blood is an independent port of part of the Python library [pytimeparse](https://github.com/wroberts/pytimeparse) 1.1.10 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: seconds from text such as "1h 32m". Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse` (`timeparse`) with `granularity`

**Limits:** ASCII text only, up to 12 digits before and 9 after the dot in one number.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pytimeparse-blood.git
cd pytimeparse-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pytimeparse")
```

## Tests

4 tests in Blood, and 1371 cases with the same result as the original. The port refused 10 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 210 durations | 1.29 | 0.391 | 3.3 times faster |
| 200 texts that are no durations | 0.422 | 0.359 | 1.2 times faster |
| One short text | 0.00406 | 0.0019 | 2.1 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pytimeparse-blood replace the Python library pytimeparse?

Only for the part it covers: `parse` (`timeparse`) with `granularity`. ASCII text only, up to 12 digits before and 9 after the dot in one number. For input it does not cover it stops with an error. You build it yourself, and importing pytimeparse still loads the original.

### Is pytimeparse-blood faster than pytimeparse?

In the main task (210 durations) this project measured 1.29 ms for the original and 0.391 ms for the Blood version, which is 3.3 times faster. No measured task was slower.

### Does pytimeparse-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
