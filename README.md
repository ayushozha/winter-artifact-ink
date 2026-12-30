# Artifact Ink

Mark research artifacts in repository notes, review exact text boundaries and save the annotations with Unicode offsets.

[Open Artifact Ink](https://winterlabs.srv1165436.hstgr.cloud/artifact-ink/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/artifact-ink/watch.html) · [Read the project notes](projects/artifact-ink/README.md)

[![Artifact Ink film poster](projects/artifact-ink/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/artifact-ink/watch.html)

Built for [READNER 2027](https://nfdi4ds.github.io/nslp-sdp-2027/docs/readner_shared_task.html). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/artifact-ink/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/artifact-ink/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py artifact-ink
```

To test the hosted app and film playback, run `python test/flows.py artifact-ink --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/artifact-ink/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/projects/artifact-ink/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/motion/artifact-ink) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/artifact-ink.mp4). The film’s SHA-256 digest is `9e3e8123631565ed0ebeac9d67e060fc4ebbe510f800f8ccb91fe3abb7ab17fb`.
