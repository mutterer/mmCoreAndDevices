AM_CXXFLAGS = $(MMDEVAPI_CXXFLAGS) $(BOOST_CPPFLAGS)
deviceadapter_LTLIBRARIES = libmmgr_dal_DemoCameraMod.la
libmmgr_dal_DemoCameraMod_la_SOURCES = \
	DemoAutoFocus.cpp \
	DemoCameraMod.cpp \
	DemoCameraMod.h \
	DemoCameraModModule.cpp \
	DemoDA.cpp \
	DemoGalvo.cpp \
	DemoHub.cpp \
	DemoImageGeneration.cpp \
	DemoImageProcessors.cpp \
	DemoMagnifier.cpp \
	DemoPumps.cpp \
	DemoShutter.cpp \
	DemoStages.cpp \
	DemoStateDevices.cpp

libmmgr_dal_DemoCameraMod_la_LDFLAGS = $(MMDEVAPI_LDFLAGS)
libmmgr_dal_DemoCameraMod_la_LIBADD = $(MMDEVAPI_LIBADD)

EXTRA_DIST = WriteCompactTiffRGB.h license.txt DemoCameraMod.vcxproj DemoCameraMod.vcxproj.filters
