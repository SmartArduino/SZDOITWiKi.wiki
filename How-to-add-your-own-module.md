To add your own module is easy. Just follow the steps below:

* Add the module source code to the path: LuaNode_Esp32/components/modules
* If you add a module, say my_module, and your code named my_module.c, then you should register your module. Use the macro named LUANODE_MODULE to register your module.
   