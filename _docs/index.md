# Home Assistant Integrations

See below the list of integrations that I have created and maintain.

## Octopus Energy

![installation_badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.octopus_energy.total)

Custom component built from the ground up to bring your Octopus Energy details into Home Assistant to help you towards a more energy efficient (and or cheaper) home.

See the [docs](https://bottlecapdave.github.io/HomeAssistant-OctopusEnergy) for more information.

## Target Timeframes

![installation_badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.target_timeframes.total)

Target timeframes was a feature that has been extracted out of the Octopus Energy integration. The idea is you can configure binary sensors that will find and turn on during the most optimal time periods based on external data sources, targeting either the lowest or highest values. What these values represent can be anything. In the original integration, the values represented cost of energy, and so the cheapest periods were discovered.

See the [docs](https://bottlecapdave.github.io/HomeAssistant-TargetTimeframes) for more information.

## Harvest TimeTracker

![installation_badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.harvest_time_tracker.total)

Custom component to allow you to interact with your [Harvest](https://www.getharvest.com/) account.

See the [docs](https://bottlecapdave.github.io/HomeAssistant-HarvestTimeTracker) for more information.

## First Bus

![installation_badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.first_bus.total)

Custom component built to bring you bus times for First Buses. This was built because buses in my area stopped having live times available in [UK Transport integration](https://www.home-assistant.io/integrations/uk_transport/), and time tabled based times were only available using the more expensive `nextbuses` call.

See the [docs](https://bottlecapdave.github.io/HomeAssistant-FirstBus) for more information.

## Smol

![installation_badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20usage&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.smol.total)

Custom component built from the ground up to bring your [Smol](https://smol.com/uk) details into Home Assistant to help you manage and keep track of your Smol subscriptions

See the [docs](https://bottlecapdave.github.io/HomeAssistant-Smol) for more information.

## Theme Park Assistant

Custom component to help you navigate through theme parks and find the rides with the best times. This integration utilises data from https://themeparks.wiki/.

See the [docs](https://bottlecapdave.github.io/HomeAssistant-ThemeParkAssistant) for more information.