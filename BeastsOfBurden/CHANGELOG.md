# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
* Support for the Asksvin from the Ashlands, mirroring the Lox support: tamed asksvin can be commanded to follow/stay, carts can attach to them, and their follow distance is configurable. New config settings: `commandAsksvin`, `attachToAsksvin`, and `followDistanceAsksvin` (defaults match the equivalent Lox settings).

## [1.1.0] - 2026-12-05
### Added
* Hold the alternate placement key (Left Shift by default) while using the cart handles to pull the cart yourself, even when a tame animal is nearby. The cart's hover text shows this control.

### Changed
* Updated for Valheim 1.0.32. Earlier versions of this mod fail to load on current Valheim.
* Built against BepInEx 5.4.23 / HarmonyX and the current Valheim assemblies.

### Removed
* The `preventTamedFearOfFire` config setting. Vanilla Valheim no longer makes tamed animals afraid of fire, so the setting had no effect. It is left over in existing config files and can be deleted.

### Fixed
* Carts in the Mountains and Deep North handle snow as in vanilla Valheim again: they slide on snow while being pulled, and leave a trail through deep snow in the Deep North.
* Possible error when a cart's attachment is destroyed while it is attached.
* The "Not in the right position" message is now shown in the player's language.
* NullReferenceException when petting or renaming Rocky pets. Rocky still can't pull carts, because it's a placed piece rather than a creature.
* Possible NullReferenceException when a tamed animal follows without a valid follow target.

### Acknowledgements
Shoutout to TastyChickenLegs for giving me the fix needed for Valheim v1 and for motivating me to get this updated

Thanks to AWL Gaming for keeping the mod running while it was unmaintained. The Rocky pet and follow-target fixes and the manual-pull control above come from their community fork: https://github.com/AWL-Gaming/BeastsOfBurden


## [1.0.4] - 2021-04-19
### Changed 
* Mod no longer checks for process valheim.exe - this means it will now load on other clients such as Linux client or dedicated server without issue. Running this mod server side is still not required but likely will be in a future version.

### Added
* Prevent Tamed Fear of Fire config setting. This prevents tamed creatures from being afraid of fire. If you enable this it will immediately apply to all tamed creatures in your area, disabling it however will not take effect until the creatures are reloaded.

## [1.0.3] - 2021-03-19
### Changed 
* Cart detach range and attachments offset are now based on the radius of the animal it is being attached to, this was to help make the mod more compatible with mods like All Tameable. Detach distance for Wolf, Boar, and Lox was replaced with Detach Distance Factor which is used for all creatures.
* attachToOtherTamed setting now defaults to True. 
* Removed logging when character type was other than Player, Boar, Wolf, or Lox. 

### Removed
* Configuration Settings for 

## [1.0.2] - 2021-03-18
### Fixed
* Cart detaches when dodging or teleporting as in vanilla Valheim

### Added
* Ability to configure which animal types can connect to cart

### Changed
* Set default cart offset for unknown animal types to be the same as used for Wolves and Boars

## [1.0.1] - 2021-03-17
### Fixed
* NullReferenceException when attaching cart to player. I wasn't able to reproduce this but I added some more aggressive null checks and cart now attaches based on Character transform not Tameable transform. Hopefully this will make it more friendly with other mods. Added additional logging around this as well. 

### Added
* This changelog :-)

## [1.0.0] - 2021-03-16
### Added
* Tamed boars and loxen can now be commanded to follow the player in the same manner as wolves in vanilla Valheim. This can be disabled via the configuration file.
* When interacting with the handles of the cart if a valid tame animal is in range the cart will attach to the nearest animal. Otherwise if the player is in a valid position the cart will attach to them.
* Animals are able to pull heavier carts than the player can, larger animals can pull heavier carts than smaller animals.
* Configuration file