# 0.2.1

* Update the vendored Dynamsoft Capture Vision desktop SDK to 3.6.6000 (was 3.6.5000) for both x64 and arm64, including the shared libraries, headers, and the Templates/Models/ParserResources set.
* No API changes: 3.6.60 only adds `IsInverted()` to the barcode result interfaces.

# 0.2.0

* Update the vendored Dynamsoft Capture Vision desktop SDK to 3.6.5000 (was 3.6.10) for both x64 and arm64, including the shared libraries, headers, and the Templates/Models/ParserResources set.
* Fix the example preview so still images are letterboxed instead of cover-cropped.

# 0.1.0

* Initial release: unified Capture Vision API with barcode, MRZ, and document boundary detection; file and raw-buffer capture; DCV settings JSON import with dynamic template-name discovery, exact named-template capture, and factory-default restore via `resetSettings()`.
