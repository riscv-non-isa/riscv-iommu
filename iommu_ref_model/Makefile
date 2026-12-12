# default; overridable via make RVI_IOMMU_MAX_ITAGS=<number>
RVI_IOMMU_MAX_ITAGS ?= 2
export RVI_IOMMU_MAX_ITAGS
SUBDIRS = libiommu libtables test
.PHONY: run
all:
	@for i in $(SUBDIRS); do \
	    echo "Building $$i";\
	    (cd $$i; $(MAKE) -s --no-print-directory clean);\
	    (cd $$i; $(MAKE) -s --no-print-directory); done
clean:
	@for i in $(SUBDIRS); do \
	    (cd $$i; $(MAKE) -s --no-print-directory clean); done

run: all
	./runtests
