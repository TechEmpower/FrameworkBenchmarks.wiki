# Simulating Production Environments

For this project, we aimed to configure every framework according to the best practices for production deployments gleaned from documentation and popular community opinion. The goal is approximating a sensible production deployment as accurately as possible. We also want this project to be as transparent as possible, which is why we have posted our test suites on [GitHub](https://github.com/TechEmpower/FrameworkBenchmarks/).

# Environment Details

For language and framework specific details, view their README within their respective [directory](https://github.com/TechEmpower/FrameworkBenchmarks/tree/master/frameworks).

## Hardware

### Citrine (Self-hosted)
  
  * `BENCHMARK_ENV=Citrine`
  * Switched 10-gigabit ethernet

#### All 3 machines: tfb-server, tfb-database, tfb-client
  
  * 28 HT Cores Intel(R) Xeon(R) Gold 5120 CPU @ 2.20GHz
  * 32GB RAM
  
_Note: Hardware details used for the various rounds can be found on the [results website](https://www.techempower.com/benchmarks/#section=environment&hw=ph&test=fortune)_

### Azure

  * `BENCHMARK_ENV=Azure`

#### All 3 machines: tfb-app-vm, tfb-data-vm, tfb-load-vm
  
  * Standard D3 v2 (4 vcpus, 14 GB memory) [details](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sizes-general#dv2-series)

_More information coming soon..._

## Operating Systems
* [Ubuntu Linux](http://www.ubuntu.com/desktop) 16.04 64-bit

## Load simulator
* [Wrk](https://github.com/wg/wrk)
