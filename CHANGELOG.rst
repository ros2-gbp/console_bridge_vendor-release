^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package console_bridge_vendor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1.10.1 (2026-12-23)
-------------------
* Remove custom ament_cppcheck usage. (`#49 <https://github.com/ros2/console_bridge_vendor/issues/49>`_)
  ament_cppcheck has been effectively dead since 2022, when it was disabled for
  the 2.x versions having very long scan times.  We haven't seemed to miss it
  in the intervening 4 years, so I think it is time to stop using it at all.
  Remove the custom ament_cppcheck setup in this repository.
* Use the SPDX identifier Apache-2.0 in package.xml license tags (`#48 <https://github.com/ros2/console_bridge_vendor/issues/48>`_)
  The <license> tags spelled the license as prose ("Apache License 2.0",
  "Apache 2.0"). Use the SPDX identifier instead so the declaration can be
  matched mechanically. The license itself does not change.
  Assisted-by: Claude Code:claude-opus-5 [git, gh]
* use C++ 20 in default. (`#47 <https://github.com/ros2/console_bridge_vendor/issues/47>`_)
* Contributors: Chris Lalancette, Michael Carroll, Tomoya Fujita

1.10.0 (2026-05-06)
-------------------

1.9.1 (2025-07-01)
------------------
* Update CMake version here and console_bridge (`#44 <https://github.com/ros2/console_bridge_vendor/issues/44>`_)
* Contributors: Alejandro Hernández Cordero

1.9.0 (2025-04-25)
------------------
* Remove CODEOWNERS and mirror-rolling-to-master workflow. (`#42 <https://github.com/ros2/console_bridge_vendor/issues/42>`_)
* Contributors: Chris Lalancette

1.8.0 (2024-04-26)
------------------
* Update quality declaration doc (`#41 <https://github.com/ros2/console_bridge_vendor/issues/41>`_)
* Contributors: Christophe Bedard
