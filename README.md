# bidama-chokkan

chokkan (直感): intuition — a System One judgment client: typed questions (noul / choice / score) in, calibrated answers out; build the `/v1/systemone` request, refuse a malformed one with every problem named, read a reply as answered / refused / blind, and read choices, confidences, probabilities, expected levels and margins

chokkan (直感): a blue bidama: intuition — a System One judgment client

## Use

In a project's Bluefile:

```
source("bidama-chokkan", "github:pleme-io/bidama-chokkan", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("chokkan", ...)
```

Act on an answer only above a calibrated margin: the caller calibrates the
probability per question (a conformal margin), never trusting the model's
stated confidence; below the margin, escalate.

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/chokkan/chokkan.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/chokkan` with its history.
