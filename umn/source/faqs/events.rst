:original_name: cci_faq_0007.html

.. _cci_faq_0007:

Events
======

Why Can't Some Pod Events Be Viewed?
------------------------------------

CCI events are reported to LTS. Flow control is performed when events are reported. If some pod events are reported too fast, flow control is triggered, which may cause event loss. By default, each event source can report a maximum of 25 events, and event reporting can be resumed in 5 minutes.
