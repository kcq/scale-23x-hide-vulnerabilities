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
* ~9000 vulnerabilities (according to Grype)
* 0 vulnerabilities after obfuscating the app image
* Still contains exploitable vulnerabilities

## Hiding Vulnerabilities the "Hard Way" / by Hand

* [`Deleting OS package metadata`](./hiding_vulnerabilities)
* Simple Dockerfile with a few `rm` commands
* Produces an image where Grype reports only ~200 vulnerabilities (down from 9000+)

## Tools

### Security Tools

* Primary tools: `Grype` and `Syft`
* Additional tools: trivy, snyk, docker scout, osv-scanner

### Vulnerability Hiding Tool

* [`MinToolkit`](https://github.com/mintoolkit/mint) (aka DockerSlim, SlimToolkit)
* Flags to use (see the README for more details):
	* `--obfuscate-metadata` - Obfuscate the operating system and application metadata to make it more challenging to identify the image components including OS and application packages.
 	* `--obfuscate-app-package-names` - Select the obfuscation mode for the application package names. 

### Container and System Tools

* `strings`
* `xxd` (and `diff`)
* `diff-so-fancy`
* `vimdiff`
* `diffoci`
* `https://ima.ge.cx`

