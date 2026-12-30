# News and upcoming Events

## December 2026

The [EnergyEnvironments](https://shepherd.cfaed.tu-dresden.de:8000/resources/EnergyEnvironment) were updated.
They offer new variants and an improved compression.
New are voltage-ramps with multiple step-sizes and -durations.
Synthetic profiles now stream with ~ 10 kiB/s (down from 270 kiB/s) and Bonito has 180 kiB/s (was 530).

The improved compression mitigates sync-issues, caused by unsymmetric routes to the time-master.
Our network is not time-aware so PTP must run in p2p-mode.
The outgoing sheep-interface uses hardware-timestamping & QoS to give PTP a higher prio.
Unfortunately the incoming sheep-interface can't get the same treatment and used to congest.
Initial tests show promising results with GPIO-Tracer recording continuous 1 MBaud UART.

## November 2026

Feature-Update:
Users can now rescale Energy-Environments with `.rescale_factor` to answer question like
"What if I use a larger solar cell?".
It's also possible to begin emulation at a later point in (long) Environments with `.time_start_offset`.
For experiments that don't require super accurate sync, but cause warnings due to very high recording-rates it is possible to raise the error-threshold. [Example-code is shown on the release-page](https://github.com/nes-lab/shepherd-webapi/releases/tag/v2026.11.1)

## October 2026

Release of two QoL-Updates!
Both updates fix a lot of the bug-sources seen in recently failed experiments.
Also, the performance of the observers was improved.
There should be no harm in activating power-tracing and gpio-tracing at the same time anymore.
Because of that the server now accepts experiments with custom samplerates in PowerTracing().
See newly added [benchmark-results for more](/content/infrastructure.md#benchmarks).

```{attention}
Experiments that fail because of a high sync-offset are likely caused by too much traffic on the network.
Reducing data-rates could circumvent that.
Users can disable power-tracing or use it with lower sample-rates or only record power instead of IV-values.
As the testbed is embedded into the infrastructure of the university, the issue can also be caused by external factors.
So rescheduling a failed experiment once or twice is encouraged!
This is an ongoing issue and will hopefully be fixed in the near future.
```

## Past Events

- our [extension of deployment](/content/deployment.md) is finished. A total of 24 nodes are now selectable for experiments. (March 2026)
- the capes of the current observers got replaced with v2.5, so the number of observable GPIO increased and the target can receive two power good signals, [see here for more info](/content/deployment.md) (March 2026)
- the Launch of public access is in January 2026
- [Our Paper introducing Shepherd Nova](https://dl.acm.org/doi/10.1145/3711875.3729146) got accepted and published at [MobiSys 2025](https://www.sigmobile.org/mobisys/2025/)
- In the second half of 2023 a semi-open instance of the Shepherd testbed went live.
