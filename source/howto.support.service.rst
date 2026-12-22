.. _howto.support.service:

Support Service Procedures
**************************

Introduction
============

OpenSVC provides commercial support on its product catalog. Active support contracts owners are able to open service requests. Contact sales@opensvc.com for quotation.

This section describe the guidelines to be assisted by our support team.

Support Ticket Opening
======================

All the channels below open a ticket in the same support system, the support portal at https://support.opensvc.com. You get an email acknowledgement with the ticket number: reply to that email to add information to the ticket.

Your organization and your contacts are registered by OpenSVC when your support contract starts. Contact support@opensvc.com to add or remove a contact.

The support hours depend on your support contract, see :ref:`howto.support.open.hours`.

Mattermost
----------

Your organization has a team on https://meet.opensvc.com. Request your access via support@opensvc.com if no invitation has been received in your mailbox.

To open a ticket, type in any channel of your team::

    /ticket

or ``/ticket <title>``. A form opens: fill in the title, the description and the severity, and click ``Create``. The ``zammad`` bot sends you the link to the new ticket in a direct message.

Premium support: for a ``Critical`` or ``Normal`` ticket, the form also proposes a phone callback. Choose ``Yes, call me back`` and enter your phone number in international format (for example ``+33 6 12 34 56 78``).

To send files, type ``/upload [duration] [description]`` in any channel of your team: a temporary upload link is posted in the channel. See :ref:`howto.support.file.exchange`.

Support Portal
--------------

The support portal is https://support.opensvc.com. It shows the tickets of your organization and their history, and lets you open a ticket and reply.

Your account is created by OpenSVC with your email address. To set your password the first time:

* open a browser to https://support.opensvc.com
* click on ``Forgot password?`` and enter your email address
* follow the link received by email, and choose your password

Then log in with your email address and password, and click on ``New Ticket``.

Email
-----

Send your request to support@opensvc.com, from the email address registered for your organization.

* put ``[CRITICAL]`` in the subject to open the ticket with the ``Critical`` severity. Without it, the ticket is ``Normal``.
* premium support: put ``[CALLBACK]`` in the subject to ask for a phone callback, and your phone number in international format in the message.

Phone Callback
--------------

With a premium support contract, OpenSVC calls you back on request:

* from Mattermost, with ``Yes, call me back`` in the ``/ticket`` form
* from the support portal, with the ``Phone callback request`` field of the ticket
* by email, with ``[CALLBACK]`` in the subject

A ``Critical`` ticket alerts the on-call team immediately, with or without a callback request. The phone callback is not available with a standard support contract.

.. warning:: please consider using the callback service for urgent purposes requiring immediate answers

.. _howto.support.data.collection:

Support Data Collection
=======================

To ease resolution, you will be asked to provide informations, config and log files related to the encountered issue 

* issue description

  * what is the ticket purpose ? (unexpected behaviour, error message, technical question, ...)
  * what is the context ? (any known cause or event related)
  * when did the problem start ?
  * what is the impact on service ?

* node & cluster configuration

  * ``/etc/opensvc/node.conf``
  * ``/etc/opensvc/cluster.conf``

* node agent log ``/var/log/opensvc/node.log``
* scheduler agent log ``/var/log/opensvc/scheduler.log``
* objects log 

  * ``/var/log/opensvc/<service>.log``
  * or
  * ``/var/log/opensvc/namespaces/<namespace>/<kind>/<service>.log``

All informations can be sent through email at ``support@opensvc.com`` or uploaded using our :ref:`howto.support.file.exchange`

.. note::
        To save time in data collection, use ``sos report``, see :ref:`howto.support.sos.report`, and send its archives when you open the ticket

.. seealso::
        see :ref:`agent.apps.naming` for object paths description


.. _howto.support.sos.report:

SOS Report Data Collection Tool
===============================

Sos (formerly known as sosreport) is an extensible, portable, support data collection tool primarily aimed at Linux distributions and other UNIX-like operating systems.

It is available on major distributions (RHEL, Ubuntu, Debian, Fedora, ...), and support OpenSVC environments from **sos version 4.2** (Debian 12 ships version 4.0, without the ``opensvc`` plugin)

::

    # check for opensvc plugin existence
    user@node:~$ sudo sos report --list-plugins | grep opensvc

    opensvc              OpenSVC cluster and services (config and state collection)

    # launch data collection on every OpenSVC cluster node
    user@node:~$ sudo sos report --enable-plugins opensvc --all-logs

Run it **on every node of the cluster**, as root, and send all the archives.

.. note::
        The ``opensvc`` plugin of the released sos versions masks the cluster secret, and copies the configuration files of the ``sec`` and ``usr`` objects with their values encrypted by this secret. It does not mask the node uuid in ``node.conf``.

If ``sos`` is not available, or its ``opensvc`` plugin is not listed, send the files listed in the :ref:`howto.support.data.collection` section.

.. seealso::
        see `Sos website <https://sos.readthedocs.io/>`_


.. _howto.support.open.hours:

Support Open Hours
==================

Depending on your support subscription, you can call use according to the table below :

===================== ========================================
Support Service Level Open Hours                                                                            
===================== ========================================
Standard              Monday to Friday 9am to 6pm (Paris time)
Premium               24x7
===================== ========================================


.. _howto.support.file.exchange:

Support File Exchange
=====================

In case you need to share files with support team, you can use either email attachment or the secure file exchange https://sfx.opensvc.com

* ask the support team for an upload link, it looks like ``https://sfx.opensvc.com/publicUpload?id=XXXX&key=YYYY``. Keep it private: anyone with the link can send files to OpenSVC.
* open the link in a browser, and drop as many files as needed
* once done, inform support team that your upload is finished

.. note::

    You can also upload files from the command line of a node, with the ``sfx-upload.sh`` script. It needs only a POSIX shell, curl and dd, and sends large files in chunks. Set the ``https_proxy`` variable if the node reaches internet through a web proxy.

::

    # export https_proxy=http://my.preferred.proxy:8080/
    # curl -fsSLO https://sfx.opensvc.com/custom/sfx-upload.sh
    # sh sfx-upload.sh 'https://sfx.opensvc.com/publicUpload?id=XXXX&key=YYYY' FILE_TO_UPLOAD.TAR.GZ

.. note::

    The ``om <svcname> support`` command uploads to the previous file exchange service, which is no longer available: use ``sos report`` instead, and send its archives with ``sfx-upload.sh`` or the browser.

Premium Support Instructions
============================

Nodes under Premium support contract must be tagged into the associated collector to ensure proper node identification and accurate billing

========== ==================================================
Tag Action Command
========== ==================================================
Set        ``om node collector tag attach --name PREMIUM_SUPPORT``
Unset      ``om node collector tag detach --name PREMIUM_SUPPORT``
Check      ``om node collector tag show``
========== ==================================================

.. note::
    
    Services running on a Premium supported node are implicitly included in the Premium support scope and billing.

Please get in touch with us for any question you may have.
