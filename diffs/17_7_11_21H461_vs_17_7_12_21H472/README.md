# 17.7.11 (21H461) .vs 17.7.12 (21H472)

> ℹ️ Skipped `sandbox`: this ipsw release has no sandbox operation table for the old kernelcache's build
>
> ℹ️ Skipped `iboot`: the 'Old' iBoot is encrypted

## Inputs

- `iPad_64bit_TouchID_ASTC_17.7.11_21H461_Restore.ipsw`
- `iPad_64bit_TouchID_ASTC_17.7.12_21H472_Restore.ipsw`

## Kernel

### Version

| iOS | Version | Build | Date |
| :-- | :------ | :---- | :--- |
| 17.7.11 *(21H461)* | 23.6.0 | 10063.142.1.703.8~1 | Fri, 11Jul2025 17:39:39 PDT |
| 17.7.12 *(21H472)* | 23.6.0 | 10063.142.1.703.8~5 | Thu, 05Nov2026 20:42:03 PST |

## MachO

### filesystem

#### ⬆️ Updated (205)

<details>
  <summary><i>View Updated</i></summary>

- [/Applications/AutoSettings.app/AutoSettings](MACHOS/filesystem/Applications/AutoSettings.app/AutoSettings.md)
- [/Applications/CarCamera.app/CarCamera](MACHOS/filesystem/Applications/CarCamera.app/CarCamera.md)
- [/Applications/FieldTest.app/FieldTest](MACHOS/filesystem/Applications/FieldTest.app/FieldTest.md)
- [/Applications/InCallService.app/InCallService](MACHOS/filesystem/Applications/InCallService.app/InCallService.md)
- [/Applications/Setup.app/Setup](MACHOS/filesystem/Applications/Setup.app/Setup.md)
- [/Library/Audio/Plug-Ins/HAL/VirtualAudio.plugin/VirtualAudio](MACHOS/filesystem/Library/Audio/Plug-Ins/HAL/VirtualAudio.plugin/VirtualAudio.md)
- [/System/Library/Audio/Plug-Ins/HAL/AppleAOPAudioPlugin.driver/AppleAOPAudioPlugin](MACHOS/filesystem/System/Library/Audio/Plug-Ins/HAL/AppleAOPAudioPlugin.driver/AppleAOPAudioPlugin.md)
- [/System/Library/DataClassMigrators/MobileAsset.migrator/MobileAsset](MACHOS/filesystem/System/Library/DataClassMigrators/MobileAsset.migrator/MobileAsset.md)
- [/System/Library/DataClassMigrators/SystemAppMigrator.migrator/SystemAppMigrator](MACHOS/filesystem/System/Library/DataClassMigrators/SystemAppMigrator.migrator/SystemAppMigrator.md)
- [/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN](MACHOS/filesystem/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN.md)
- [/System/Library/Frameworks/Accounts.framework/accountsd](MACHOS/filesystem/System/Library/Frameworks/Accounts.framework/accountsd.md)
- [/System/Library/Frameworks/AdAttributionKit.framework/Support/attributionkitd](MACHOS/filesystem/System/Library/Frameworks/AdAttributionKit.framework/Support/attributionkitd.md)
- [/System/Library/Frameworks/ClassKit.framework/progressd](MACHOS/filesystem/System/Library/Frameworks/ClassKit.framework/progressd.md)
- [/System/Library/Frameworks/CoreImage.framework/ccportrait_builtins_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/ccportrait_builtins_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreImage.framework/coreui_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/coreui_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreImage.framework/photo_style_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/photo_style_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreImage.framework/portrait_filters_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/portrait_filters_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreImage.framework/portrait_filters_fullsize_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/portrait_filters_fullsize_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreImage.framework/redeye_repair_archive_bin.metallib](MACHOS/filesystem/System/Library/Frameworks/CoreImage.framework/redeye_repair_archive_bin.metallib.md)
- [/System/Library/Frameworks/CoreTelephony.framework/Support/CommCenter](MACHOS/filesystem/System/Library/Frameworks/CoreTelephony.framework/Support/CommCenter.md)
- [/System/Library/Frameworks/FinanceKit.framework/financed](MACHOS/filesystem/System/Library/Frameworks/FinanceKit.framework/financed.md)
- [/System/Library/Frameworks/ManagedAppDistribution.framework/Support/managedappdistributiond](MACHOS/filesystem/System/Library/Frameworks/ManagedAppDistribution.framework/Support/managedappdistributiond.md)
- [/System/Library/Frameworks/ManagedSettings.framework/ManagedSettingsAgent](MACHOS/filesystem/System/Library/Frameworks/ManagedSettings.framework/ManagedSettingsAgent.md)
- [/System/Library/Frameworks/ProximityReader.framework/merchantd](MACHOS/filesystem/System/Library/Frameworks/ProximityReader.framework/merchantd.md)
- [/System/Library/Frameworks/StoreKit.framework/Support/storekitd](MACHOS/filesystem/System/Library/Frameworks/StoreKit.framework/Support/storekitd.md)
- [/System/Library/Frameworks/Translation.framework/translationd](MACHOS/filesystem/System/Library/Frameworks/Translation.framework/translationd.md)
- [/System/Library/Messages/iMessageApps/SafetyMonitorMessages.bundle/SafetyMonitorMessages](MACHOS/filesystem/System/Library/Messages/iMessageApps/SafetyMonitorMessages.bundle/SafetyMonitorMessages.md)
- [/System/Library/PrivateFrameworks/ABMHelper.framework/Support/abm-helper](MACHOS/filesystem/System/Library/PrivateFrameworks/ABMHelper.framework/Support/abm-helper.md)
- [/System/Library/PrivateFrameworks/ActivityAwardsServices.framework/activityawardsd](MACHOS/filesystem/System/Library/PrivateFrameworks/ActivityAwardsServices.framework/activityawardsd.md)
- [/System/Library/PrivateFrameworks/AppConduit.framework/Support/appconduitd](MACHOS/filesystem/System/Library/PrivateFrameworks/AppConduit.framework/Support/appconduitd.md)
- [/System/Library/PrivateFrameworks/AppInstallationMetrics.framework/Support/appinstallationmetricsd](MACHOS/filesystem/System/Library/PrivateFrameworks/AppInstallationMetrics.framework/Support/appinstallationmetricsd.md)
- [/System/Library/PrivateFrameworks/AppStoreComponents.framework/Support/appstorecomponentsd](MACHOS/filesystem/System/Library/PrivateFrameworks/AppStoreComponents.framework/Support/appstorecomponentsd.md)
- [/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Support/appstored](MACHOS/filesystem/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Support/appstored.md)
- [/System/Library/PrivateFrameworks/AskPermission.framework/Support/askpermissiond](MACHOS/filesystem/System/Library/PrivateFrameworks/AskPermission.framework/Support/askpermissiond.md)
- [/System/Library/PrivateFrameworks/AssistantServices.framework/assistantd](MACHOS/filesystem/System/Library/PrivateFrameworks/AssistantServices.framework/assistantd.md)
- [/System/Library/PrivateFrameworks/BarcodeSupport.framework/com.apple.BarcodeSupport.BarcodeNotificationService](MACHOS/filesystem/System/Library/PrivateFrameworks/BarcodeSupport.framework/com.apple.BarcodeSupport.BarcodeNotificationService.md)
- [/System/Library/PrivateFrameworks/BookDataStore.framework/Support/bookdatastored](MACHOS/filesystem/System/Library/PrivateFrameworks/BookDataStore.framework/Support/bookdatastored.md)
- [/System/Library/PrivateFrameworks/BookLibraryCore.framework/Support/bookassetd](MACHOS/filesystem/System/Library/PrivateFrameworks/BookLibraryCore.framework/Support/bookassetd.md)
- [/System/Library/PrivateFrameworks/BusinessChatService.framework/businessservicesd](MACHOS/filesystem/System/Library/PrivateFrameworks/BusinessChatService.framework/businessservicesd.md)
- [/System/Library/PrivateFrameworks/CalendarDaemon.framework/Support/calaccessd](MACHOS/filesystem/System/Library/PrivateFrameworks/CalendarDaemon.framework/Support/calaccessd.md)
- [/System/Library/PrivateFrameworks/ChronoCore.framework/Support/chronod](MACHOS/filesystem/System/Library/PrivateFrameworks/ChronoCore.framework/Support/chronod.md)
- [/System/Library/PrivateFrameworks/CloudDocsDaemon.framework/bird](MACHOS/filesystem/System/Library/PrivateFrameworks/CloudDocsDaemon.framework/bird.md)
- [/System/Library/PrivateFrameworks/CloudKitDaemon.framework/Support/cloudd](MACHOS/filesystem/System/Library/PrivateFrameworks/CloudKitDaemon.framework/Support/cloudd.md)
- [/System/Library/PrivateFrameworks/ContinuousDialogManagerService.framework/assistant_cdmd](MACHOS/filesystem/System/Library/PrivateFrameworks/ContinuousDialogManagerService.framework/assistant_cdmd.md)
- [/System/Library/PrivateFrameworks/CoreCDP.framework/cdpd](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreCDP.framework/cdpd.md)
- [/System/Library/PrivateFrameworks/CoreDuetContext.framework/Resources/contextstored](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreDuetContext.framework/Resources/contextstored.md)
- [/System/Library/PrivateFrameworks/CoreFollowUp.framework/followupd](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreFollowUp.framework/followupd.md)
- [/System/Library/PrivateFrameworks/CoreSpeech.framework/speechmodeltrainingd](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreSpeech.framework/speechmodeltrainingd.md)
- [/System/Library/PrivateFrameworks/CoreSuggestions.framework/reversetemplated](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreSuggestions.framework/reversetemplated.md)
- [/System/Library/PrivateFrameworks/CoreThreadRadio.framework/threadradiod](MACHOS/filesystem/System/Library/PrivateFrameworks/CoreThreadRadio.framework/threadradiod.md)
- [/System/Library/PrivateFrameworks/DVTInstrumentsFoundation.framework/DTServiceHub](MACHOS/filesystem/System/Library/PrivateFrameworks/DVTInstrumentsFoundation.framework/DTServiceHub.md)
- [/System/Library/PrivateFrameworks/DataAccess.framework/Support/dataaccessd](MACHOS/filesystem/System/Library/PrivateFrameworks/DataAccess.framework/Support/dataaccessd.md)
- [/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/DesktopServicesHelper](MACHOS/filesystem/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/DesktopServicesHelper.md)
- [/System/Library/PrivateFrameworks/ExchangeSync.framework/Support/exchangesyncd](MACHOS/filesystem/System/Library/PrivateFrameworks/ExchangeSync.framework/Support/exchangesyncd.md)
- [/System/Library/PrivateFrameworks/Eyedropper.framework/Support/eyedropperd](MACHOS/filesystem/System/Library/PrivateFrameworks/Eyedropper.framework/Support/eyedropperd.md)
- [/System/Library/PrivateFrameworks/FitnessCoachingServices.framework/fitnesscoachingd](MACHOS/filesystem/System/Library/PrivateFrameworks/FitnessCoachingServices.framework/fitnesscoachingd.md)
- [/System/Library/PrivateFrameworks/GenerationalStorage.framework/revisiond](MACHOS/filesystem/System/Library/PrivateFrameworks/GenerationalStorage.framework/revisiond.md)
- [/System/Library/PrivateFrameworks/GroupKit.framework/groupkitd](MACHOS/filesystem/System/Library/PrivateFrameworks/GroupKit.framework/groupkitd.md)
- [/System/Library/PrivateFrameworks/HearingCore.framework/heard](MACHOS/filesystem/System/Library/PrivateFrameworks/HearingCore.framework/heard.md)
- [/System/Library/PrivateFrameworks/HomeKitDaemon.framework/Support/homed](MACHOS/filesystem/System/Library/PrivateFrameworks/HomeKitDaemon.framework/Support/homed.md)
- [/System/Library/PrivateFrameworks/IAP.framework/Support/iap2d](MACHOS/filesystem/System/Library/PrivateFrameworks/IAP.framework/Support/iap2d.md)
- [/System/Library/PrivateFrameworks/IAPAuthentication.framework/Support/iapauthd](MACHOS/filesystem/System/Library/PrivateFrameworks/IAPAuthentication.framework/Support/iapauthd.md)
- [/System/Library/PrivateFrameworks/IDS.framework/identityservicesd.app/identityservicesd](MACHOS/filesystem/System/Library/PrivateFrameworks/IDS.framework/identityservicesd.app/identityservicesd.md)
- [/System/Library/PrivateFrameworks/IMCore.framework/imagent.app/imagent](MACHOS/filesystem/System/Library/PrivateFrameworks/IMCore.framework/imagent.app/imagent.md)
- [/System/Library/PrivateFrameworks/InstallCoordination.framework/Support/installcoordination_proxy](MACHOS/filesystem/System/Library/PrivateFrameworks/InstallCoordination.framework/Support/installcoordination_proxy.md)
- [/System/Library/PrivateFrameworks/InstallCoordination.framework/Support/installcoordinationd](MACHOS/filesystem/System/Library/PrivateFrameworks/InstallCoordination.framework/Support/installcoordinationd.md)
- [/System/Library/PrivateFrameworks/MapsSuggestions.framework/destinationd](MACHOS/filesystem/System/Library/PrivateFrameworks/MapsSuggestions.framework/destinationd.md)
- [/System/Library/PrivateFrameworks/MapsSupport.framework/geocorrectiond](MACHOS/filesystem/System/Library/PrivateFrameworks/MapsSupport.framework/geocorrectiond.md)
- [/System/Library/PrivateFrameworks/MapsSupport.framework/mapspushd](MACHOS/filesystem/System/Library/PrivateFrameworks/MapsSupport.framework/mapspushd.md)
- [/System/Library/PrivateFrameworks/MapsSync.framework/mapssyncd](MACHOS/filesystem/System/Library/PrivateFrameworks/MapsSync.framework/mapssyncd.md)
- [/System/Library/PrivateFrameworks/MediaAnalysis.framework/mediaanalysisd](MACHOS/filesystem/System/Library/PrivateFrameworks/MediaAnalysis.framework/mediaanalysisd.md)
- [/System/Library/PrivateFrameworks/MediaServices.framework/Support/mediaartworkd](MACHOS/filesystem/System/Library/PrivateFrameworks/MediaServices.framework/Support/mediaartworkd.md)
- [/System/Library/PrivateFrameworks/MediaStream.framework/Support/mstreamd](MACHOS/filesystem/System/Library/PrivateFrameworks/MediaStream.framework/Support/mstreamd.md)
- [/System/Library/PrivateFrameworks/MentalHealthUI.framework/archive.metallib](MACHOS/filesystem/System/Library/PrivateFrameworks/MentalHealthUI.framework/archive.metallib.md)
- [/System/Library/PrivateFrameworks/MessagesBlastDoorSupport.framework/XPCServices/MessagesBlastDoorService.xpc/MessagesBlastDoorService](MACHOS/filesystem/System/Library/PrivateFrameworks/MessagesBlastDoorSupport.framework/XPCServices/MessagesBlastDoorService.xpc/MessagesBlastDoorService.md)
- [/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/Support/accessoryupdaterd](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/Support/accessoryupdaterd.md)
- [/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/XPCServices/EAUpdaterService.xpc/EAUpdaterService](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/XPCServices/EAUpdaterService.xpc/EAUpdaterService.md)
- [/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/XPCServices/UARPUpdaterServiceLegacyAudio.xpc/UARPUpdaterServiceLegacyAudio](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileAccessoryUpdater.framework/XPCServices/UARPUpdaterServiceLegacyAudio.xpc/UARPUpdaterServiceLegacyAudio.md)
- [/System/Library/PrivateFrameworks/MobileBackup.framework/backupd](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileBackup.framework/backupd.md)
- [/System/Library/PrivateFrameworks/MobileInstallation.framework/XPCServices/com.apple.MobileInstallationHelperService.xpc/com.apple.MobileInstallationHelperService](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileInstallation.framework/XPCServices/com.apple.MobileInstallationHelperService.xpc/com.apple.MobileInstallationHelperService.md)
- [/System/Library/PrivateFrameworks/MobileTimer.framework/Executables/mobiletimerd](MACHOS/filesystem/System/Library/PrivateFrameworks/MobileTimer.framework/Executables/mobiletimerd.md)
- [/System/Library/PrivateFrameworks/MusicLibrary.framework/Support/medialibraryd](MACHOS/filesystem/System/Library/PrivateFrameworks/MusicLibrary.framework/Support/medialibraryd.md)
- [/System/Library/PrivateFrameworks/NanoSystemSettings.framework/nanosystemsettingsd](MACHOS/filesystem/System/Library/PrivateFrameworks/NanoSystemSettings.framework/nanosystemsettingsd.md)
- [/System/Library/PrivateFrameworks/NewsServices.framework/nanonewscd](MACHOS/filesystem/System/Library/PrivateFrameworks/NewsServices.framework/nanonewscd.md)
- [/System/Library/PrivateFrameworks/PassKitCore.framework/passd](MACHOS/filesystem/System/Library/PrivateFrameworks/PassKitCore.framework/passd.md)
- [/System/Library/PrivateFrameworks/PrivacyAccounting.framework/Versions/A/Resources/privacyaccountingd](MACHOS/filesystem/System/Library/PrivateFrameworks/PrivacyAccounting.framework/Versions/A/Resources/privacyaccountingd.md)
- [/System/Library/PrivateFrameworks/ReminderKitUI.framework/PlugIns/com.apple.ReminderKitUI.ReminderCreationViewService.appex/com.apple.ReminderKitUI.ReminderCreationViewService](MACHOS/filesystem/System/Library/PrivateFrameworks/ReminderKitUI.framework/PlugIns/com.apple.ReminderKitUI.ReminderCreationViewService.appex/com.apple.ReminderKitUI.ReminderCreationViewService.md)
- [/System/Library/PrivateFrameworks/ScreenTimeCore.framework/ScreenTimeAgent](MACHOS/filesystem/System/Library/PrivateFrameworks/ScreenTimeCore.framework/ScreenTimeAgent.md)
- [/System/Library/PrivateFrameworks/SeymourServices.framework/fitcored](MACHOS/filesystem/System/Library/PrivateFrameworks/SeymourServices.framework/fitcored.md)
- [/System/Library/PrivateFrameworks/SeymourServices.framework/fitcoresessiond](MACHOS/filesystem/System/Library/PrivateFrameworks/SeymourServices.framework/fitcoresessiond.md)
- [/System/Library/PrivateFrameworks/SiriTTSService.framework/sirittsd](MACHOS/filesystem/System/Library/PrivateFrameworks/SiriTTSService.framework/sirittsd.md)
- [/System/Library/PrivateFrameworks/SiriVOX.framework/SiriHeadlessService](MACHOS/filesystem/System/Library/PrivateFrameworks/SiriVOX.framework/SiriHeadlessService.md)
- [/System/Library/PrivateFrameworks/SleepDaemon.framework/sleepd](MACHOS/filesystem/System/Library/PrivateFrameworks/SleepDaemon.framework/sleepd.md)
- [/System/Library/PrivateFrameworks/StatusKit.framework/StatusKitAgent](MACHOS/filesystem/System/Library/PrivateFrameworks/StatusKit.framework/StatusKitAgent.md)
- [/System/Library/PrivateFrameworks/StreamingExtractor.framework/XPCServices/STExtractionService.privileged.xpc/STExtractionService.privileged](MACHOS/filesystem/System/Library/PrivateFrameworks/StreamingExtractor.framework/XPCServices/STExtractionService.privileged.xpc/STExtractionService.privileged.md)
- [/System/Library/PrivateFrameworks/StreamingExtractor.framework/XPCServices/STExtractionService.xpc/STExtractionService](MACHOS/filesystem/System/Library/PrivateFrameworks/StreamingExtractor.framework/XPCServices/STExtractionService.xpc/STExtractionService.md)
- [/System/Library/PrivateFrameworks/StreamingZip.framework/XPCServices/com.apple.StreamingUnzipService.privileged.xpc/com.apple.StreamingUnzipService.privileged](MACHOS/filesystem/System/Library/PrivateFrameworks/StreamingZip.framework/XPCServices/com.apple.StreamingUnzipService.privileged.xpc/com.apple.StreamingUnzipService.privileged.md)
- [/System/Library/PrivateFrameworks/StreamingZip.framework/XPCServices/com.apple.StreamingUnzipService.xpc/com.apple.StreamingUnzipService](MACHOS/filesystem/System/Library/PrivateFrameworks/StreamingZip.framework/XPCServices/com.apple.StreamingUnzipService.xpc/com.apple.StreamingUnzipService.md)
- [/System/Library/PrivateFrameworks/Synapse.framework/Support/contentlinkingd](MACHOS/filesystem/System/Library/PrivateFrameworks/Synapse.framework/Support/contentlinkingd.md)
- [/System/Library/PrivateFrameworks/SystemStatusServer.framework/Support/systemstatusd](MACHOS/filesystem/System/Library/PrivateFrameworks/SystemStatusServer.framework/Support/systemstatusd.md)
- [/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd](MACHOS/filesystem/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd.md)
- [/System/Library/PrivateFrameworks/TextToSpeechVoiceBankingSupport.framework/Support/voicebankingd](MACHOS/filesystem/System/Library/PrivateFrameworks/TextToSpeechVoiceBankingSupport.framework/Support/voicebankingd.md)
- [/System/Library/PrivateFrameworks/UsageTracking.framework/UsageTrackingAgent](MACHOS/filesystem/System/Library/PrivateFrameworks/UsageTracking.framework/UsageTrackingAgent.md)
- [/System/Library/PrivateFrameworks/UserActivity.framework/Agents/useractivityd](MACHOS/filesystem/System/Library/PrivateFrameworks/UserActivity.framework/Agents/useractivityd.md)
- [/System/Library/PrivateFrameworks/VoiceServices.framework/Support/voiced](MACHOS/filesystem/System/Library/PrivateFrameworks/VoiceServices.framework/Support/voiced.md)
- [/System/Library/PrivateFrameworks/WebPrivacy.framework/webprivacyd](MACHOS/filesystem/System/Library/PrivateFrameworks/WebPrivacy.framework/webprivacyd.md)
- [/System/Library/PrivateFrameworks/WirelessInsights.framework/Support/wirelessinsightsd](MACHOS/filesystem/System/Library/PrivateFrameworks/WirelessInsights.framework/Support/wirelessinsightsd.md)
- [/System/Library/PrivateFrameworks/iTunesStore.framework/Support/itunesstored](MACHOS/filesystem/System/Library/PrivateFrameworks/iTunesStore.framework/Support/itunesstored.md)
- [/System/Library/SyncBundles/Books.syncBundle/Books](MACHOS/filesystem/System/Library/SyncBundles/Books.syncBundle/Books.md)
- [/System/Library/SyncBundles/ProofingPlugin.syncBundle/ProofingPlugin](MACHOS/filesystem/System/Library/SyncBundles/ProofingPlugin.syncBundle/ProofingPlugin.md)
- [/System/Library/VideoProcessors/CCPortrait.bundle/ccportrait_archive_bin.metallib](MACHOS/filesystem/System/Library/VideoProcessors/CCPortrait.bundle/ccportrait_archive_bin.metallib.md)
- [/private/var/staged_system_apps/Measure.app/Measure](MACHOS/filesystem/private/var/staged_system_apps/Measure.app/Measure.md)
- [/private/var/staged_system_apps/MobileNotes.app/MobileNotes](MACHOS/filesystem/private/var/staged_system_apps/MobileNotes.app/MobileNotes.md)
- [/private/var/staged_system_apps/MobileNotes.app/PlugIns/com.apple.mobilenotes.SharingExtension.appex/com.apple.mobilenotes.SharingExtension](MACHOS/filesystem/private/var/staged_system_apps/MobileNotes.app/PlugIns/com.apple.mobilenotes.SharingExtension.appex/com.apple.mobilenotes.SharingExtension.md)
- [/private/var/staged_system_apps/MobileNotes.app/PlugIns/com.apple.mobilenotes.WidgetExtension.appex/com.apple.mobilenotes.WidgetExtension](MACHOS/filesystem/private/var/staged_system_apps/MobileNotes.app/PlugIns/com.apple.mobilenotes.WidgetExtension.appex/com.apple.mobilenotes.WidgetExtension.md)
- [/private/var/staged_system_apps/Podcasts.app/Frameworks/AppStoreKit.framework/AppStoreKit](MACHOS/filesystem/private/var/staged_system_apps/Podcasts.app/Frameworks/AppStoreKit.framework/AppStoreKit.md)
- [/private/var/staged_system_apps/Podcasts.app/Frameworks/NowPlayingUI.framework/NowPlayingUI](MACHOS/filesystem/private/var/staged_system_apps/Podcasts.app/Frameworks/NowPlayingUI.framework/NowPlayingUI.md)
- [/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersIntentsExtension.appex/RemindersIntentsExtension](MACHOS/filesystem/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersIntentsExtension.appex/RemindersIntentsExtension.md)
- [/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersSharingExtension.appex/RemindersSharingExtension](MACHOS/filesystem/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersSharingExtension.appex/RemindersSharingExtension.md)
- [/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersWidgetExtension.appex/RemindersWidgetExtension](MACHOS/filesystem/private/var/staged_system_apps/Reminders.app/PlugIns/RemindersWidgetExtension.appex/RemindersWidgetExtension.md)
- [/private/var/staged_system_apps/Reminders.app/Reminders](MACHOS/filesystem/private/var/staged_system_apps/Reminders.app/Reminders.md)
- [/sbin/launchd](MACHOS/filesystem/sbin/launchd.md)
- [/usr/bin/afktool](MACHOS/filesystem/usr/bin/afktool.md)
- [/usr/bin/footprint](MACHOS/filesystem/usr/bin/footprint.md)
- [/usr/lib/dyld](MACHOS/filesystem/usr/lib/dyld.md)
- [/usr/libexec/MTLAssetUpgraderD](MACHOS/filesystem/usr/libexec/MTLAssetUpgraderD.md)
- [/usr/libexec/NANDTaskScheduler](MACHOS/filesystem/usr/libexec/NANDTaskScheduler.md)
- [/usr/libexec/PowerUIAgent](MACHOS/filesystem/usr/libexec/PowerUIAgent.md)
- [/usr/libexec/PreboardService](MACHOS/filesystem/usr/libexec/PreboardService.md)
- [/usr/libexec/SidecarRelay](MACHOS/filesystem/usr/libexec/SidecarRelay.md)
- [/usr/libexec/UniversalControl](MACHOS/filesystem/usr/libexec/UniversalControl.md)
- [/usr/libexec/ViewHierarchyAgent](MACHOS/filesystem/usr/libexec/ViewHierarchyAgent.md)
- [/usr/libexec/adprivacyd](MACHOS/filesystem/usr/libexec/adprivacyd.md)
- [/usr/libexec/amfid](MACHOS/filesystem/usr/libexec/amfid.md)
- [/usr/libexec/arkitd](MACHOS/filesystem/usr/libexec/arkitd.md)
- [/usr/libexec/assessmentagent](MACHOS/filesystem/usr/libexec/assessmentagent.md)
- [/usr/libexec/avconferenced](MACHOS/filesystem/usr/libexec/avconferenced.md)
- [/usr/libexec/batteryalgorithmsd](MACHOS/filesystem/usr/libexec/batteryalgorithmsd.md)
- [/usr/libexec/betaenrollmentd](MACHOS/filesystem/usr/libexec/betaenrollmentd.md)
- [/usr/libexec/carkitd](MACHOS/filesystem/usr/libexec/carkitd.md)
- [/usr/libexec/ciphermld](MACHOS/filesystem/usr/libexec/ciphermld.md)
- [/usr/libexec/companion_proxy](MACHOS/filesystem/usr/libexec/companion_proxy.md)
- [/usr/libexec/continuitycaptured](MACHOS/filesystem/usr/libexec/continuitycaptured.md)
- [/usr/libexec/coordinated](MACHOS/filesystem/usr/libexec/coordinated.md)
- [/usr/libexec/coreidvd](MACHOS/filesystem/usr/libexec/coreidvd.md)
- [/usr/libexec/countryd](MACHOS/filesystem/usr/libexec/countryd.md)
- [/usr/libexec/cryptexd](MACHOS/filesystem/usr/libexec/cryptexd.md)
- [/usr/libexec/diagnosticextensionsd](MACHOS/filesystem/usr/libexec/diagnosticextensionsd.md)
- [/usr/libexec/dockaccessoryd](MACHOS/filesystem/usr/libexec/dockaccessoryd.md)
- [/usr/libexec/eligibilityd](MACHOS/filesystem/usr/libexec/eligibilityd.md)
- [/usr/libexec/fairplaydeviceidentityd](MACHOS/filesystem/usr/libexec/fairplaydeviceidentityd.md)
- [/usr/libexec/findmybeaconingd](MACHOS/filesystem/usr/libexec/findmybeaconingd.md)
- [/usr/libexec/findmydeviced](MACHOS/filesystem/usr/libexec/findmydeviced.md)
- [/usr/libexec/findmylocated](MACHOS/filesystem/usr/libexec/findmylocated.md)
- [/usr/libexec/fmfd](MACHOS/filesystem/usr/libexec/fmfd.md)
- [/usr/libexec/gputoolsserviced](MACHOS/filesystem/usr/libexec/gputoolsserviced.md)
- [/usr/libexec/locationd](MACHOS/filesystem/usr/libexec/locationd.md)
- [/usr/libexec/lockdownd](MACHOS/filesystem/usr/libexec/lockdownd.md)
- [/usr/libexec/magicswitchd](MACHOS/filesystem/usr/libexec/magicswitchd.md)
- [/usr/libexec/mdmd](MACHOS/filesystem/usr/libexec/mdmd.md)
- [/usr/libexec/mdmuserd](MACHOS/filesystem/usr/libexec/mdmuserd.md)
- [/usr/libexec/mediaplaybackd](MACHOS/filesystem/usr/libexec/mediaplaybackd.md)
- [/usr/libexec/mediasetupd](MACHOS/filesystem/usr/libexec/mediasetupd.md)
- [/usr/libexec/metrickitd](MACHOS/filesystem/usr/libexec/metrickitd.md)
- [/usr/libexec/microstackshot](MACHOS/filesystem/usr/libexec/microstackshot.md)
- [/usr/libexec/mlruntimed](MACHOS/filesystem/usr/libexec/mlruntimed.md)
- [/usr/libexec/mobile_installation_proxy](MACHOS/filesystem/usr/libexec/mobile_installation_proxy.md)
- [/usr/libexec/mobileactivationd](MACHOS/filesystem/usr/libexec/mobileactivationd.md)
- [/usr/libexec/mobileassetd](MACHOS/filesystem/usr/libexec/mobileassetd.md)
- [/usr/libexec/naturallanguaged](MACHOS/filesystem/usr/libexec/naturallanguaged.md)
- [/usr/libexec/neagent](MACHOS/filesystem/usr/libexec/neagent.md)
- [/usr/libexec/nearbyd](MACHOS/filesystem/usr/libexec/nearbyd.md)
- [/usr/libexec/networkserviceproxy](MACHOS/filesystem/usr/libexec/networkserviceproxy.md)
- [/usr/libexec/nfcd](MACHOS/filesystem/usr/libexec/nfcd.md)
- [/usr/libexec/pipelined](MACHOS/filesystem/usr/libexec/pipelined.md)
- [/usr/libexec/pkd](MACHOS/filesystem/usr/libexec/pkd.md)
- [/usr/libexec/proactiveeventtrackerd](MACHOS/filesystem/usr/libexec/proactiveeventtrackerd.md)
- [/usr/libexec/promotedcontentd](MACHOS/filesystem/usr/libexec/promotedcontentd.md)
- [/usr/libexec/ptpd](MACHOS/filesystem/usr/libexec/ptpd.md)
- [/usr/libexec/routined](MACHOS/filesystem/usr/libexec/routined.md)
- [/usr/libexec/rtcreportingd](MACHOS/filesystem/usr/libexec/rtcreportingd.md)
- [/usr/libexec/safetyalertsd](MACHOS/filesystem/usr/libexec/safetyalertsd.md)
- [/usr/libexec/sharingd](MACHOS/filesystem/usr/libexec/sharingd.md)
- [/usr/libexec/siriknowledged](MACHOS/filesystem/usr/libexec/siriknowledged.md)
- [/usr/libexec/softposreaderd](MACHOS/filesystem/usr/libexec/softposreaderd.md)
- [/usr/libexec/swcd](MACHOS/filesystem/usr/libexec/swcd.md)
- [/usr/libexec/symptomsd](MACHOS/filesystem/usr/libexec/symptomsd.md)
- [/usr/libexec/symptomsd-diag](MACHOS/filesystem/usr/libexec/symptomsd-diag.md)
- [/usr/libexec/terminusd](MACHOS/filesystem/usr/libexec/terminusd.md)
- [/usr/libexec/thermalmonitord](MACHOS/filesystem/usr/libexec/thermalmonitord.md)
- [/usr/libexec/triald](MACHOS/filesystem/usr/libexec/triald.md)
- [/usr/libexec/videocodecd](MACHOS/filesystem/usr/libexec/videocodecd.md)
- [/usr/libexec/wifianalyticsd](MACHOS/filesystem/usr/libexec/wifianalyticsd.md)
- [/usr/libexec/wifip2pd](MACHOS/filesystem/usr/libexec/wifip2pd.md)
- [/usr/libexec/xpcproxy](MACHOS/filesystem/usr/libexec/xpcproxy.md)
- [/usr/libexec/xpcroleaccountd](MACHOS/filesystem/usr/libexec/xpcroleaccountd.md)
- [/usr/sbin/BTLEServer](MACHOS/filesystem/usr/sbin/BTLEServer.md)
- [/usr/sbin/BlueTool](MACHOS/filesystem/usr/sbin/BlueTool.md)
- [/usr/sbin/WirelessRadioManagerd](MACHOS/filesystem/usr/sbin/WirelessRadioManagerd.md)
- [/usr/sbin/bluetoothd](MACHOS/filesystem/usr/sbin/bluetoothd.md)
- [/usr/sbin/distnoted](MACHOS/filesystem/usr/sbin/distnoted.md)
- [/usr/sbin/mDNSResponder](MACHOS/filesystem/usr/sbin/mDNSResponder.md)
- [/usr/sbin/mDNSResponderHelper](MACHOS/filesystem/usr/sbin/mDNSResponderHelper.md)
- [/usr/sbin/otctl](MACHOS/filesystem/usr/sbin/otctl.md)
- [/usr/sbin/wifid](MACHOS/filesystem/usr/sbin/wifid.md)

</details>

### AppOS

#### ⬆️ Updated (2)

- [/usr/libexec/safarifetcherd](MACHOS/AppOS/usr/libexec/safarifetcherd.md)
- [/usr/libexec/webinspectord](MACHOS/AppOS/usr/libexec/webinspectord.md)

## DSC

### WebKit

| iOS | Version |
| :-- | :------ |
| 17.7.11 *(21H461)* | 618.10.1.10.2 |
| 17.7.12 *(21H472)* | 618.10.1.10.2 |

### Dylibs

#### ⬆️ Updated (74)

<details>
  <summary><i>View Updated</i></summary>

- [/System/Library/Frameworks/Accelerate.framework/Frameworks/vecLib.framework/libBNNS.dylib](DYLIBS/System/Library/Frameworks/Accelerate.framework/Frameworks/vecLib.framework/libBNNS.dylib.md)
- [/System/Library/Frameworks/AudioToolbox.framework/AudioCodecs](DYLIBS/System/Library/Frameworks/AudioToolbox.framework/AudioCodecs.md)
- [/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox](DYLIBS/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox.md)
- [/System/Library/Frameworks/AudioToolbox.framework/libAudioDSP.dylib](DYLIBS/System/Library/Frameworks/AudioToolbox.framework/libAudioDSP.dylib.md)
- [/System/Library/Frameworks/Contacts.framework/Contacts](DYLIBS/System/Library/Frameworks/Contacts.framework/Contacts.md)
- [/System/Library/Frameworks/CoreLocation.framework/CoreLocation](DYLIBS/System/Library/Frameworks/CoreLocation.framework/CoreLocation.md)
- [/System/Library/Frameworks/CoreMotion.framework/CoreMotion](DYLIBS/System/Library/Frameworks/CoreMotion.framework/CoreMotion.md)
- [/System/Library/Frameworks/CoreTelephony.framework/CoreTelephony](DYLIBS/System/Library/Frameworks/CoreTelephony.framework/CoreTelephony.md)
- [/System/Library/Frameworks/IOKit.framework/Versions/A/IOKit](DYLIBS/System/Library/Frameworks/IOKit.framework/Versions/A/IOKit.md)
- [/System/Library/Frameworks/Metal.framework/Metal](DYLIBS/System/Library/Frameworks/Metal.framework/Metal.md)
- [/System/Library/Frameworks/MultipeerConnectivity.framework/MultipeerConnectivity](DYLIBS/System/Library/Frameworks/MultipeerConnectivity.framework/MultipeerConnectivity.md)
- [/System/Library/Frameworks/OpenGLES.framework/libGLProgrammability.dylib](DYLIBS/System/Library/Frameworks/OpenGLES.framework/libGLProgrammability.dylib.md)
- [/System/Library/Frameworks/QuartzCore.framework/QuartzCore](DYLIBS/System/Library/Frameworks/QuartzCore.framework/QuartzCore.md)
- [/System/Library/Frameworks/SceneKit.framework/SceneKit](DYLIBS/System/Library/Frameworks/SceneKit.framework/SceneKit.md)
- [/System/Library/Frameworks/StoreKit.framework/StoreKit](DYLIBS/System/Library/Frameworks/StoreKit.framework/StoreKit.md)
- [/System/Library/Frameworks/SwiftUI.framework/SwiftUI](DYLIBS/System/Library/Frameworks/SwiftUI.framework/SwiftUI.md)
- [/System/Library/Health/FeedItemPlugins/MenstrualCyclesAppPlugin.healthplugin/MenstrualCyclesAppPlugin](DYLIBS/System/Library/Health/FeedItemPlugins/MenstrualCyclesAppPlugin.healthplugin/MenstrualCyclesAppPlugin.md)
- [/System/Library/PrivateFrameworks/Bom.framework/Bom](DYLIBS/System/Library/PrivateFrameworks/Bom.framework/Bom.md)
- [/System/Library/PrivateFrameworks/CallHistory.framework/CallHistory](DYLIBS/System/Library/PrivateFrameworks/CallHistory.framework/CallHistory.md)
- [/System/Library/PrivateFrameworks/ContainerManagerCommon.framework/ContainerManagerCommon](DYLIBS/System/Library/PrivateFrameworks/ContainerManagerCommon.framework/ContainerManagerCommon.md)
- [/System/Library/PrivateFrameworks/CoreNavigation.framework/CoreNavigation](DYLIBS/System/Library/PrivateFrameworks/CoreNavigation.framework/CoreNavigation.md)
- [/System/Library/PrivateFrameworks/CoreUARP.framework/CoreUARP](DYLIBS/System/Library/PrivateFrameworks/CoreUARP.framework/CoreUARP.md)
- [/System/Library/PrivateFrameworks/FeatureStore.framework/FeatureStore](DYLIBS/System/Library/PrivateFrameworks/FeatureStore.framework/FeatureStore.md)
- [/System/Library/PrivateFrameworks/FocusSettingsUI.framework/FocusSettingsUI](DYLIBS/System/Library/PrivateFrameworks/FocusSettingsUI.framework/FocusSettingsUI.md)
- [/System/Library/PrivateFrameworks/GPUCompiler.framework/Libraries/libGPUCompilerUtils.dylib](DYLIBS/System/Library/PrivateFrameworks/GPUCompiler.framework/Libraries/libGPUCompilerUtils.dylib.md)
- [/System/Library/PrivateFrameworks/GameKitServices.framework/GameKitServices](DYLIBS/System/Library/PrivateFrameworks/GameKitServices.framework/GameKitServices.md)
- [/System/Library/PrivateFrameworks/Haptics.framework/Haptics](DYLIBS/System/Library/PrivateFrameworks/Haptics.framework/Haptics.md)
- [/System/Library/PrivateFrameworks/HealthRecordsUI.framework/HealthRecordsUI](DYLIBS/System/Library/PrivateFrameworks/HealthRecordsUI.framework/HealthRecordsUI.md)
- [/System/Library/PrivateFrameworks/IMTranscoderAgent.framework/IMTranscoderAgent](DYLIBS/System/Library/PrivateFrameworks/IMTranscoderAgent.framework/IMTranscoderAgent.md)
- [/System/Library/PrivateFrameworks/IconServices.framework/IconServices](DYLIBS/System/Library/PrivateFrameworks/IconServices.framework/IconServices.md)
- [/System/Library/PrivateFrameworks/InertiaCam.framework/InertiaCam](DYLIBS/System/Library/PrivateFrameworks/InertiaCam.framework/InertiaCam.md)
- [/System/Library/PrivateFrameworks/InstalledContentLibrary.framework/InstalledContentLibrary](DYLIBS/System/Library/PrivateFrameworks/InstalledContentLibrary.framework/InstalledContentLibrary.md)
- [/System/Library/PrivateFrameworks/IntelligencePlatformCore.framework/IntelligencePlatformCore](DYLIBS/System/Library/PrivateFrameworks/IntelligencePlatformCore.framework/IntelligencePlatformCore.md)
- [/System/Library/PrivateFrameworks/MapsSuggestions.framework/MapsSuggestions](DYLIBS/System/Library/PrivateFrameworks/MapsSuggestions.framework/MapsSuggestions.md)
- [/System/Library/PrivateFrameworks/MediaExperience.framework/MediaExperience](DYLIBS/System/Library/PrivateFrameworks/MediaExperience.framework/MediaExperience.md)
- [/System/Library/PrivateFrameworks/NotesEditor.framework/NotesEditor](DYLIBS/System/Library/PrivateFrameworks/NotesEditor.framework/NotesEditor.md)
- [/System/Library/PrivateFrameworks/PaperBoardUI.framework/PaperBoardUI](DYLIBS/System/Library/PrivateFrameworks/PaperBoardUI.framework/PaperBoardUI.md)
- [/System/Library/PrivateFrameworks/PhotosGraph.framework/PhotosGraph](DYLIBS/System/Library/PrivateFrameworks/PhotosGraph.framework/PhotosGraph.md)
- [/System/Library/PrivateFrameworks/Recap.framework/Recap](DYLIBS/System/Library/PrivateFrameworks/Recap.framework/Recap.md)
- [/System/Library/PrivateFrameworks/RemindersIntentsFramework.framework/RemindersIntentsFramework](DYLIBS/System/Library/PrivateFrameworks/RemindersIntentsFramework.framework/RemindersIntentsFramework.md)
- [/System/Library/PrivateFrameworks/RemindersUICore.framework/RemindersUICore](DYLIBS/System/Library/PrivateFrameworks/RemindersUICore.framework/RemindersUICore.md)
- [/System/Library/PrivateFrameworks/SDAPI.framework/SDAPI](DYLIBS/System/Library/PrivateFrameworks/SDAPI.framework/SDAPI.md)
- [/System/Library/PrivateFrameworks/SiriCalendarIntents.framework/SiriCalendarIntents](DYLIBS/System/Library/PrivateFrameworks/SiriCalendarIntents.framework/SiriCalendarIntents.md)
- [/System/Library/PrivateFrameworks/SiriInformationSearch.framework/SiriInformationSearch](DYLIBS/System/Library/PrivateFrameworks/SiriInformationSearch.framework/SiriInformationSearch.md)
- [/System/Library/PrivateFrameworks/SleepHealthUI.framework/SleepHealthUI](DYLIBS/System/Library/PrivateFrameworks/SleepHealthUI.framework/SleepHealthUI.md)
- [/System/Library/PrivateFrameworks/SwiftNN.framework/SwiftNN](DYLIBS/System/Library/PrivateFrameworks/SwiftNN.framework/SwiftNN.md)
- [/System/Library/PrivateFrameworks/TSReading.framework/TSReading](DYLIBS/System/Library/PrivateFrameworks/TSReading.framework/TSReading.md)
- [/System/Library/PrivateFrameworks/TrialServer.framework/TrialServer](DYLIBS/System/Library/PrivateFrameworks/TrialServer.framework/TrialServer.md)
- [/System/Library/PrivateFrameworks/VoiceTrigger.framework/VoiceTrigger](DYLIBS/System/Library/PrivateFrameworks/VoiceTrigger.framework/VoiceTrigger.md)
- [/System/Library/PrivateFrameworks/WPDaemon.framework/WPDaemon](DYLIBS/System/Library/PrivateFrameworks/WPDaemon.framework/WPDaemon.md)
- [/System/Library/PrivateFrameworks/WiFiCloudSyncEngine.framework/WiFiCloudSyncEngine](DYLIBS/System/Library/PrivateFrameworks/WiFiCloudSyncEngine.framework/WiFiCloudSyncEngine.md)
- [/System/Library/PrivateFrameworks/iWorkImport.framework/Frameworks/TSApplication.framework/TSApplication](DYLIBS/System/Library/PrivateFrameworks/iWorkImport.framework/Frameworks/TSApplication.framework/TSApplication.md)
- [/System/Library/VideoDecoders/H264H8.videodecoder](DYLIBS/System/Library/VideoDecoders/H264H8.videodecoder.md)
- [/System/Library/VideoDecoders/MP4VH8.videodecoder](DYLIBS/System/Library/VideoDecoders/MP4VH8.videodecoder.md)
- [/System/Library/VideoProcessors/GNR.videoprocessor](DYLIBS/System/Library/VideoProcessors/GNR.videoprocessor.md)
- [/usr/lib/dyld](DYLIBS/usr/lib/dyld.md)
- [/usr/lib/libAudioToolboxUtility.dylib](DYLIBS/usr/lib/libAudioToolboxUtility.dylib.md)
- [/usr/lib/libMobileGestalt.dylib](DYLIBS/usr/lib/libMobileGestalt.dylib.md)
- [/usr/lib/libPN548_API.dylib](DYLIBS/usr/lib/libPN548_API.dylib.md)
- [/usr/lib/libSoftwareUpdateSSO.dylib](DYLIBS/usr/lib/libSoftwareUpdateSSO.dylib.md)
- [/usr/lib/libauthinstall.dylib](DYLIBS/usr/lib/libauthinstall.dylib.md)
- [/usr/lib/libboringssl.dylib](DYLIBS/usr/lib/libboringssl.dylib.md)
- [/usr/lib/libcoreroutine.dylib](DYLIBS/usr/lib/libcoreroutine.dylib.md)
- [/usr/lib/libcryptex.dylib](DYLIBS/usr/lib/libcryptex.dylib.md)
- [/usr/lib/libcryptex_core.dylib](DYLIBS/usr/lib/libcryptex_core.dylib.md)
- [/usr/lib/libcryptex_interface.dylib](DYLIBS/usr/lib/libcryptex_interface.dylib.md)
- [/usr/lib/libcryptex_trampoline.dylib](DYLIBS/usr/lib/libcryptex_trampoline.dylib.md)
- [/usr/lib/libimage4.dylib](DYLIBS/usr/lib/libimage4.dylib.md)
- [/usr/lib/libmobileassetd.dylib](DYLIBS/usr/lib/libmobileassetd.dylib.md)
- [/usr/lib/libolaf.dylib](DYLIBS/usr/lib/libolaf.dylib.md)
- [/usr/lib/libsandbox.1.dylib](DYLIBS/usr/lib/libsandbox.1.dylib.md)
- [/usr/lib/system/libsystem_containermanager.dylib](DYLIBS/usr/lib/system/libsystem_containermanager.dylib.md)
- [/usr/lib/updaters/libVinylUpdater.dylib](DYLIBS/usr/lib/updaters/libVinylUpdater.dylib.md)
- [/usr/lib/usd/libusd_ms.dylib](DYLIBS/usr/lib/usd/libusd_ms.dylib.md)

</details>

## Files

### 🆕 New

#### filesystem (4)

- `/private/var/staged_system_apps/Files.app/Metadata.appintents/nlu/en_US.0e1804931fb326d44e545c93ae576148.version`
- `/private/var/staged_system_apps/Freeform.app/Metadata.appintents/nlu/en_US.c0983417a2cf74f6ccbb0f63acfad8e7.version`
- `/private/var/staged_system_apps/Tips.app/Metadata.appintents/nlu/en_US.6a9bca145a82b6bc93722a2e52a4fc7c.version`
- `/private/var/staged_system_apps/VoiceMemos.app/Metadata.appintents/nlu/en_US.dfd8de894ab41cf5d00c99992ab16265.version`

### ❌ Removed

#### filesystem (4)

- `/private/var/staged_system_apps/Files.app/Metadata.appintents/nlu/en_US.d42d25f37f80fb370601258736e0d91b.version`
- `/private/var/staged_system_apps/Freeform.app/Metadata.appintents/nlu/en_US.9108c9bbedfe62b106192cd9508e4fb3.version`
- `/private/var/staged_system_apps/Tips.app/Metadata.appintents/nlu/en_US.5e0153f9617eab90d7cc1b48bbea8a76.version`
- `/private/var/staged_system_apps/VoiceMemos.app/Metadata.appintents/nlu/en_US.f26a36037113a7b8a0325ff1aa110392.version`

## EOF
