Use cases
UC-01: Normal process measurement

Actor:

Process control system

Scenario:

The PLC continuously reads the measured level value.

Expected result:

Measurement is delivered every second.

UC-02: Commissioning

Actor:

Service technician

Scenario:

The technician connects a laptop to the Ethernet service interface and configures:

tank height
medium type
damping
output scaling

Open question:

Is authentication required during commissioning?

UC-03: Firmware update

Actor:

Service technician

Scenario:

A firmware package is uploaded through the Ethernet service interface.

Open questions:

package authenticity
integrity verification
authorization
audit logging
UC-04: Remote diagnostics

Actor:

Maintenance engineer

Scenario:

Diagnostic information is retrieved through the plant network.

Open questions:

network segmentation assumptions
authentication
encrypted communication
access control