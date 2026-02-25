FAQ / troubleshooting

* Nuitrack*
-- install Nuitrack app and setup the licences with your cameras (quit Nuitrack when you use \psi)
-- if Nuitrack do not find find its config files on his data folder, gives permission files to the data folder:
icacls "C:\Program Files\Nuitrack\nuitrack\nuitrack\data" /grant cdumas:F /T

* Whisper*
-- download/install a model
-- check the nupkg of Whisper are installed with the WhisperRemoteApp
-- micros in the "Change Sound System" windows configuration app
--- in Communications tab / do nothing
--- DVI / select General / use this device (enable)
--- DJI / uncheck Advanced / Allow applications to take exclusive control of this device
-- install Whisper and CUDA ?

* Unity
** add the symbol PSI_TCP_STREAMS in ProjectSettings / Player / Other settings / Script Compilation / Scripting Define Symbols
** do not touch the "Topic Name" of Psi exporter unless they are already defined in saac\Applications\ServerApplication\Examples\test.json
** folder saac\Applications\ServerApplication\Examples has to be configured in ServerApplication Configuration tab / Extra Configuraion so test/test.dll can be found

* Psi Studio
** add the dll for visualisation (Settings / additional Assemblies)

