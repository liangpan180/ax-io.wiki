Welcome to the ax-io wiki!

First commit clone code from accelio code.

Then we need simplify its code, because we only use rdma function(accelio support tcp/rdma).

Another way, accelio support kernel and usr code, but we only need usr code.

For finish our simplify work, we did on this map:


    1. delelte its test, benchmark, perf, tools and etc.

    2. delete kernel code.

    3. delete tcp code.

    4. delete struct xio_transport_base: combine xio_transport_base and xio_rdma_transport to xio_transport_handle

    5. delete struct xio_transport.

    6. delete some #ifdef used less.