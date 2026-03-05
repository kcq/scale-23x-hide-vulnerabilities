# Workshop: These Are NOT the Vulnerabilities You Are Looking For: Hiding Vulnerabilities in Containers

# Outline

* Demo the Magic :-)
* Setup your environment so you can reproduce the results the "hard way"
* Interactive session exploring the following concepts:
	* How modern container scanners actually work under the hood (OS/package metadata, filesystem walks, SBOM heuristics, language-specific manifests, etc.).
	* A number of techniques for hiding vulnerable code from those scanners without patching anything, including:
	* Breaking the link between vulnerable libraries and package metadata.
	* Restructuring images and layers so scanners misclassify or ignore key files.


## Node.js Demo App

* [`node.js demo app`](./node)

## Tools

### Security Tools

* Primary tools: `Grype` and `Syft`
* Additional tools: trivy, snyk, docker scout, osv-scanner

### Vulnerability Hiding Tool

* `MinToolkit` (aka DockerSlim, SlimToolkit)

### Container and System Tools

* `strings`
* `xxd` (and `diff`)
* `diff-so-fancy`
* `vimdiff`
* `diffoci`
* `https://ima.ge.cx`

