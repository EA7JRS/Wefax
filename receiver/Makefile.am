bin_PROGRAMS = wefaxreceiver
wefaxreceiver_SOURCES = main.c iq_ring.c iq_source.h rtl_source.c file_source.c sdrplay_source.c \
	kiwi_source.c kiwi_proto.c kiwi_proto.h hackrf_source.c decim.c decim.h rtl_decim.c rtl_decim.h sdr_inuse.c sdr_inuse.h \
	channel.c channel.h wefax_decoder.c wefax_decoder.h png_out.c png_out.h \
	store.c store.h schedule.c schedule.h navtex_share.c navtex_share.h
wefaxreceiver_LDADD = $(RECEIVER_LIBS)
wefaxreceiver_LDFLAGS = -pthread
AM_CPPFLAGS = -DDATA_DIR=\"/opt/Wefax\" -DSTATIONS_FILE=\"/opt/Wefax/build/estaciones.json\"
AM_CFLAGS = -Wall -Wextra

# make check: the decoder alone, the whole chain from receiver samples to a PNG, and the rest
check_PROGRAMS = test_decoder test_channel test_store test_kiwi test_hackrf test_rtl test_inuse
TESTS = test_decoder test_channel test_store test_kiwi test_hackrf test_rtl test_inuse
test_inuse_SOURCES = ../test/test_inuse.c sdr_inuse.c sdr_inuse.h
test_rtl_SOURCES = ../test/test_rtl.c rtl_decim.c rtl_decim.h
test_rtl_LDADD = -lm
test_hackrf_SOURCES = ../test/test_hackrf.c decim.c wefax_decoder.c channel.c
test_kiwi_SOURCES = ../test/test_kiwi.c kiwi_proto.c wefax_decoder.c channel.c
test_decoder_SOURCES = ../test/test_decoder.c wefax_decoder.c
test_channel_SOURCES = ../test/test_channel.c wefax_decoder.c channel.c png_out.c
test_store_SOURCES = ../test/test_store.c store.c schedule.c navtex_share.c
CLEANFILES = -r test_data

wefaxdir = /opt/Wefax
# The directory of the charts and the database belong to whoever ran "sudo make install"
install-data-hook:
	$(MKDIR_P) $(DESTDIR)$(wefaxdir)/charts
	@chmod 775 $(DESTDIR)$(wefaxdir) $(DESTDIR)$(wefaxdir)/charts
	@# in a root session there is no SUDO_USER: then, the user tools/instalar-servicios.sh noted down
	@if [ -z "$(DESTDIR)" ] && [ "$$(id -u)" = 0 ] && { [ -z "$$SUDO_USER" ] || [ "$$SUDO_USER" = root ]; }; then \
	  echo "AVISO: sesion de root. Instale con su usuario normal y sudo (sudo make install): como root las carpetas pueden quedar a nombre de root y los servicios no podran escribir en ellas." >&2; \
	fi
	@if [ -z "$(DESTDIR)" ]; then \
	  U="$$SUDO_USER"; \
	  if [ -z "$$U" ] || [ "$$U" = root ]; then U="$$(sed -n 's/^USUARIO=//p' /usr/local/share/wefax/actualizar.conf 2>/dev/null | head -1)"; fi; \
	  if [ -n "$$U" ] && id "$$U" >/dev/null 2>&1; then chown "$$U" $(wefaxdir) $(wefaxdir)/charts; fi; \
	fi
