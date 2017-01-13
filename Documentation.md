* **[C++ Exception ABI](http://mentorembedded.github.io/cxx-abi/abi-eh.html)**
This was originally defined specifically for Itanium, but in the meantime it's being used pretty much for all other platforms, too.
* **[C++ Exception ABI Extensions](https://www.kernel.org/pub/linux/devel/gcc/unwind/)**
These extensions were defined by H.J. Lu with help from the GCC and Intel compiler teams to plug some holes which were not covered by the original C++ ABI spec and caused some compatibility problems.
* **[IA-64 (Itanium) unwind conventions](http://www.intel.com/content/www/us/en/design/resource-design-center.html)**
See Chapter 11, ``Stack Unwinding and Exception Handling'' and Appendix B, ``Unwind Descriptor Record Format''.
* **[DWARF-2/3 unwind conventions](http://eagercon.com/dwarf/dwarf3std.htm)**
See Section 6.4. Caveat: GCC uses an extended version of what is being documented here. Some of it has been documented as part of the Linux Standards Base, but much of it is currently ``documented'' in the form of source code, only.