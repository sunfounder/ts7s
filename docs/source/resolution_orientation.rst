.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

Changing Screen Resolution or Orientation
===========================================

When you insert an SD card with a pre-installed operating system into your Raspberry Pi and power on the display, the desktop should appear on the screen automatically.

The latest Raspberry Pi OS (Bookworm and later) includes several useful built-in features, such as a virtual on-screen keyboard and long-press support for context menus. These functions work out of the box and require no additional configuration.

In addition to these features, you can further customize your display by changing the screen resolution or adjusting the screen orientation to better suit your usage scenario.

The following sections guide you through these settings step by step.

Using an On-Screen Keyboard
-------------------------------------

Raspberry Pi OS Bookworm and later come with the **Squeekboard** on-screen keyboard enabled by default. The keyboard automatically appears when text input is required and hides itself when it is no longer needed.  

For applications that do not automatically trigger text input detection, you can manually show or hide the keyboard by clicking the keyboard icon located at the right end of the taskbar.

.. image:: img/keyboard_right.png
   :width: 600

Alternatively, you can configure the on-screen keyboard to always show, show only when a touchscreen is detected, or remain disabled via the **Display** tab in **Raspberry Pi Configuration** or through the **Display** section of ``raspi-config``.

#. You can also open the display configuration interface by clicking **Raspberry Pi icon** -> **Preferences** -> **Control Centre** on the taskbar.

   .. image:: img/rpi_centre.png
      :width: 600

#. Click the **Display** tab. In the **On-screen keyboard** section, you can choose between **Enabled always**, **Enabled if touchscreen found**, or **Disabled**.

   .. image:: img/keyboard_enable.png
      :width: 600

Changing the Screen Resolution
-------------------------------------

#. Open the display configuration interface by clicking **Raspberry Pi icon** -> **Preferences** -> **Control Centre** on the taskbar.

   .. image:: img/rpi_centre.png
      :width: 600

#. Scroll down to the **Screen** section.

   .. image:: img/centre_screen.png
      :width: 600

#. Select the resolution you want.

   .. image:: img/resolution_set.png
      :width: 600

#. After clicking **Apply**, a countdown dialog will appear asking you to confirm the new settings.  
   
   * If the display looks correct, click **OK** to keep the changes.  
   * If **OK** is not clicked before the countdown ends, the system will automatically revert to the previous resolution.

   .. image:: img/resolution_ok.png
      :width: 600

Changing Screen Orientation
--------------------------------

If you need to physically rotate the screen or mount it in a specific position:

#. Open the display configuration interface by clicking **Raspberry Pi icon** -> **Preferences** -> **Control Centre** on the taskbar.

   .. image:: img/rpi_centre.png
      :width: 600

#. Scroll down to the **Screen** section.

   .. image:: img/centre_screen.png
      :width: 600

#. Select the desired orientation, such as Left, Inverted, or Right.

   .. image:: img/centre_orientation.png
      :width: 600

#. After clicking **Apply**, a countdown dialog will appear asking you to confirm the new settings.  
   
   * If the display looks correct, click **OK** to keep the changes.  
   * If **OK** is not clicked before the countdown ends, the system will automatically revert to the previous orientation.

   .. image:: img/resolution_ok.png
      :width: 600
