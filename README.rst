.. image:: https://img.shields.io/badge/sitcomtn--171-lsst.io-brightgreen.svg
   :target: https://sitcomtn-171.lsst.io
.. image:: https://github.com/lsst-sitcom/sitcomtn-171/workflows/CI/badge.svg
   :target: https://github.com/lsst-sitcom/sitcomtn-171/actions/

###############################
The M1M3 Thermal Control System
###############################

SITCOMTN-171
============

This technote gives an overview of the M1M3 thermal control system, including discussion of both the hardware and the software, the thermocouples that are used to track the bulk temperature and gradients across the mirror, and the different metrics that correlate with delivered image quality.

**Links:**

- Publication URL: https://sitcomtn-171.lsst.io
- Alternative editions: https://sitcomtn-171.lsst.io/v
- GitHub repository: https://github.com/lsst-sitcom/sitcomtn-171
- Build system: https://github.com/lsst-sitcom/sitcomtn-171/actions/


Build this technical note
=========================

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

.. code-block:: bash

   git clone https://github.com/lsst-sitcom/sitcomtn-171
   cd sitcomtn-171
   make init
   make html

Repeat the ``make html`` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run ``make clean``.

The built technote is located at ``_build/html/index.html``.

Publishing changes to the web
=============================

This technote is published to https://sitcomtn-171.lsst.io whenever you push changes to the ``main`` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://sitcomtn-171.lsst.io/v.

Editing this technical note
===========================

The main content of this technote is in ``index.rst`` (a reStructuredText file).
Metadata and configuration is in the ``technote.toml`` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
