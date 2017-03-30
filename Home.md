## Add build revision and timestamp to binary
```
diff --git a/Makefile b/Makefile
index 5548c67..89cc72f 100644
--- a/Makefile
+++ b/Makefile
@@ -115,6 +115,11 @@ LDSCRIPT= ld_eeprom_emu.ld
 
 # C sources that can be compiled in ARM or THUMB mode depending on the global
 # setting.
+GIT_REV=$(shell git rev-parse HEAD | cut -c1-7)
+timestamp.c:
+       @date +'const char timestamp[] = "%Y-%m-%d %H:%M:%S";' > $@
+       @echo  'const char gitrev[] = "$(GIT_REV)";' >> $@
+
 CSRC = $(STARTUPSRC) \
        $(KERNSRC) \
        $(PORTSRC) \
@@ -150,6 +155,7 @@ CSRC = $(STARTUPSRC) \
        flash_helper.c \
        mc_interface.c \
        mcpwm_foc.c \
+       timestamp.c \
        $(HWSRC) \
        $(APPSRC) \
        $(NRFSRC)
@@ -266,6 +272,7 @@ endif
 
 build/$(PROJECT).bin: build/$(PROJECT).elf 
        $(BIN) build/$(PROJECT).elf build/$(PROJECT).bin
+       rm -rf timestamp.c
 
 # Program
 upload: build/$(PROJECT).bin
```