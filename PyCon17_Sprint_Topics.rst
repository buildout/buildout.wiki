===================================
Possible PyCon 2017 Sprint Projects
===================================

#. Investigate not using setuptools.

   - We're already using functions from pip to install wheels.

   - I suspect a lot of our problems and implementation complexities
     arise from setuptools concept that don't fit our needs well.  It
     made sense to try to conform to these when setuptools was the
     "standard" library but this is no longer the case.  A good example
     of this is environments.

   - If we choose a wholesale reimplementation, then maybe a rename is in order.

#. WTF Python namespace packages.  Pip seems to remove __init__ modules
   when installing in Python 3.  Buildout probably isn't, but you can't
   mix having or not having __init__ modules.  We need to understand
   this better and harmonize.

#. Windows tests vis AppVeyor.

#. New simpler bootstrap script that doesn't use ez_setup.  Maybe
   something super simple, like:

   - Publish a zip file that contains eggs for buildout and it's
     dependencies and a bootstrap script that runs buildout with it's
     path set to the list of eggs.

   - Publish a bootstrap script that downloads and extracts the zip and
     runs the contained script.

   Or something similarly simple, but the bootstrap script that gets
   checked into projects should be dead simple and unlikely to change.

#. `Some changes to improve bootstrapping, upgrading and pinning
   <Bootstrapping_Upgrading_Pinning_Oh_My>`_
