.. Document meta

:orphan:

.. Anchors

.. _ansible_collections.netapp.azure.azure_rm_netapp_snapshot_module:

.. Anchors: short name for ansible.builtin

.. Anchors: aliases



.. Title

netapp.azure.azure_rm_netapp_snapshot -- Manage NetApp Azure Files Snapshot
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. Collection note

.. note::
    This plugin is part of the `netapp.azure collection <https://galaxy.ansible.com/netapp/azure>`_ (version 21.3.0).

    To install it use: :code:`ansible-galaxy collection install netapp.azure`.

    To use it in a playbook, specify: :code:`netapp.azure.azure_rm_netapp_snapshot`.

.. version_added

.. versionadded:: 19.10.0 of netapp.azure

.. contents::
   :local:
   :depth: 1

.. Deprecated


Synopsis
--------

.. Description

- Create and delete NetApp Azure Snapshot.


.. Aliases


.. Requirements

Requirements
------------
The below requirements are needed on the host that executes this module.

- python >= 2.7
- azure >= 2.0.0
- Python azure-mgmt. Install using 'pip install azure-mgmt'
- Python azure-mgmt-netapp. Install using 'pip install azure-mgmt-netapp'
- For authentication with Azure NetApp log in before you run your tasks or playbook with ``az login``.


.. Options

Parameters
----------

.. raw:: html

    <table  border=0 cellpadding=0 class="documentation-table">
        <tr>
            <th colspan="1">Parameter</th>
            <th>Choices/<font color="blue">Defaults</font></th>
                        <th width="100%">Comments</th>
        </tr>
                    <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-account_name"></div>
                    <b>account_name</b>
                    <a class="ansibleOptionLink" href="#parameter-account_name" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                 / <span style="color: red">required</span>                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>The name of the NetApp account.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-location"></div>
                    <b>location</b>
                    <a class="ansibleOptionLink" href="#parameter-location" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>Resource location.</div>
                                            <div>Required for create.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-name"></div>
                    <b>name</b>
                    <a class="ansibleOptionLink" href="#parameter-name" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                 / <span style="color: red">required</span>                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>The name of the snapshot.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-pool_name"></div>
                    <b>pool_name</b>
                    <a class="ansibleOptionLink" href="#parameter-pool_name" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                 / <span style="color: red">required</span>                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>The name of the capacity pool.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-resource_group"></div>
                    <b>resource_group</b>
                    <a class="ansibleOptionLink" href="#parameter-resource_group" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                 / <span style="color: red">required</span>                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>Name of the resource group.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-state"></div>
                    <b>state</b>
                    <a class="ansibleOptionLink" href="#parameter-state" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                                    </div>
                                                        </td>
                                <td>
                                                                                                                            <ul style="margin: 0; padding: 0"><b>Choices:</b>
                                                                                                                                                                <li>absent</li>
                                                                                                                                                                                                <li><div style="color: blue"><b>present</b>&nbsp;&larr;</div></li>
                                                                                    </ul>
                                                                            </td>
                                                                <td>
                                            <div>State <code>present</code> will check that the snapshot exists with the requested configuration.</div>
                                            <div>State <code>absent</code> will delete the snapshot.</div>
                                                        </td>
            </tr>
                                <tr>
                                                                <td colspan="1">
                    <div class="ansibleOptionAnchor" id="parameter-volume_name"></div>
                    <b>volume_name</b>
                    <a class="ansibleOptionLink" href="#parameter-volume_name" title="Permalink to this option"></a>
                    <div style="font-size: small">
                        <span style="color: purple">string</span>
                                                 / <span style="color: red">required</span>                    </div>
                                                        </td>
                                <td>
                                                                                                                                                            </td>
                                                                <td>
                                            <div>The name of the volume.</div>
                                                        </td>
            </tr>
                        </table>
    <br/>

.. Notes

Notes
-----

.. note::
   - The modules prefixed with azure_rm_netapp are built to support the Cloud Volume Services for Azure NetApp Files.

.. Seealso

See Also
--------

.. seealso::

   `Sign in with Azure CLI <https://docs.microsoft.com/en-us/cli/azure/authenticate-azure-cli?view=azure-cli-latest>`_
       How to authenticate using the ``az login`` command.

.. Examples

Examples
--------

.. code-block:: yaml+jinja

    

    - name: Create Azure NetApp Snapshot
      azure_rm_netapp_snapshot:
        resource_group: myResourceGroup
        account_name: tests-netapp
        pool_name: tests-pool
        volume_name: tests-volume2
        name: tests-snapshot
        location: eastus

    - name: Delete Azure NetApp Snapshot
      azure_rm_netapp_snapshot:
        state: absent
        resource_group: myResourceGroup
        account_name: tests-netapp
        pool_name: tests-pool
        volume_name: tests-volume2
        name: tests-snapshot





.. Facts


.. Return values


..  Status (Presently only deprecated)


.. Authors

Authors
~~~~~~~

- NetApp Ansible Team (@carchi8py) <ng-ansibleteam@netapp.com>



.. Parsing errors

