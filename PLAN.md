our goal is to extend pycapnp such that it can compile a capnproto schema to python, just like it can for c++:
  capnp compile -oc++ myschema.capnp
  capnp compile -opython myschema.capnp

the output should match the existing pycapnp API, such that users can trivially switch between the compiled python and the existing pycapnp dynamic API.
users should not have to change anything about their actual code, which means we need strict API compatibility between the two.
the wire/binary format must also match, so we can interop with other modules in the system using pycapnp or c++ capnproto.
the generated code must be Python, no C++, Cython, etc. imports are fine though, such as struct module.

---

additional context:
we use pycapnp in opendbc (it's in .context/opendbc/) and spend a lot of CPU time in pycapnp.
I suspect this is mostly FFI overhead, which is the motivation for native python compilation.
we only need to support the surface area of the API needed for opendbc. do no implement anything extra, such as RPC.
we must cover everything used by opendbc, such that we can fully move over to compiled python.

---

workflow:
* first, evaluate what surface area opendbc uses and write a benchmark for it
* next, implement the native python capnp compiler
* then, compare with the benchmark tool against the dynamic pycapnp and make sure performance is better
* then, extend pycapnp's existing test suite to cover our new compiled schema
* once pycapnp's tests are working, use our new pycapnp in .context/opendbc/ and make sure it's tests pass with the new compiled output
