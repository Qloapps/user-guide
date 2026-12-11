# Channel Manager

The **Channel Manager** menu is added by the **QloApps Channel Manager Connector** module, which is installed by default. It connects QloApps with the QloApps Channel Manager and helps hoteliers to manage the property details and bookings across multiple Online Travel Agencies (OTAs) and online distribution channels.

It ensures real-time synchronization, eliminating manual effort and reducing errors.

To know more about the QloApps Channel Manager, visit the **[QloApps Channel Manager](https://qloapps.com/qloapps-channel-manager/)** guide.

## **Connection status**
Until the property is connected, the **Channel Manager** page displays the current connection status with the channel manager.
  - **Connection status:** Indicates whether the property is **Connected** or **Not Connected**.
  - **Last updated:** Shows the last synchronization timestamp.
  Example: *"Connection status : Not Connected"*

- The connection status reflects whether bookings are successfully fetched from the **QloApps Channel Manager**.

   ![cm](./channel-manager.png)

## **What is channel manager?**
A **channel manager** is a centralized software that synchronizes availabilities and details of the property across all platforms i.e. online travel agencies (OTA) and other online distribution channels.

QloApps channel manager synchronizes inventory, rates, restrictions with all connected OTA channels and automated bookings sync connected OTAs and QloApps PMS.

For more details, visit the **[What is the role of a Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-0)** guide.

To start using the QloApps Channel Manager, you first need to create an account. To know how, visit the **[How to start using QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-1)** guide. The list of the OTAs supported by the QloApps Channel Manager is available in **[Popular OTA Integrations Supported by QloApps Channel Manager](https://qloapps.com/qloapps-channel-manager/#section-2)**.

## **Advantages of Channel Manager**
- Hoteliers need not to worry about problems like over-bookings, inconsistent inventory management, and missed opportunities.
- Real-time sync with the world's most popular OTA channels like Booking, MakeMyTrip, Expedia, Airbnb, Agoda, Google Hotels, and many more.
- Provides an intuitive & analytical dashboard that brings useful data and stats. For more details, visit the **[QloApps Channel Manager Dashboard](https://qloapps.com/qloapps-channel-manager/#section-7)** guide.
- With the one-click rate and inventory updates, directly push availability and rates on the connected OTA channels. For more details, visit the **[Price And Inventory Management](https://qloapps.com/qloapps-channel-manager/#section-31)** guide.
- Already integrated with QloApps PMS that auto-synchronize inventories for the bookings created on QloApps PMS and connected OTA channels.
- Getting more property impressions by travellers on the world's leading Online Travel Agencies as well as on the QloApps Hotel booking website will boost your online brand visibility and returns you more reservations.

## **How to connect with channel manager?**
Follow these simple steps to establish a connection:

1. **Enable QloApps Webservice:**
   - Navigate to the **Webservice** page (**Advanced Parameters > Webservice**) and enable the QloApps webservice.
   - Create a webservice key and enable all the required APIs.
   - For the detailed steps, visit the **[Credentials for API Key (webservice key)](https://qloapps.com/qloapps-channel-manager/#section-43)** guide.

2. **Create an Account on the Channel Manager:**
   - Create an account on the channel manager using the **Connect It Now** link.
   - For the registration details, visit the **[Process of Account Creation for QloApps Channel Manager](https://qloapps.com/qloapps-channel-manager/#section-3)** guide. A new account gets a 15-day free trial period, and in the trial plan the price and inventory of the property are not synchronized. To upgrade the plan, visit **[How To Upgrade the Plan of QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-57)**.

3. **Enter Webservice Credentials in Channel Manager:**
   - Enter the QloApps webservice credentials under the **PMS settings** of the channel manager. The credentials are the **QloApps Webservice Key**, the **QloApps Webservice URL** and the **QloApps TimeZone**. After filling in the fields, click **Test connection**.
   - For more details, visit the **[How to get credentials from QloApps?](https://qloapps.com/qloapps-channel-manager/#section-42)** guide.

4. **Synchronize and Map Data:**
   - Synchronize and map the QloApps hotels and room types in the channel manager to ensure accurate data exchange.
   - For the mapping steps, visit the **[Properties / Room Mapping](https://qloapps.com/qloapps-channel-manager/#section-46)** guide. To synchronize the inventory, visit **[Inventory Synchronization](https://qloapps.com/qloapps-channel-manager/#section-49)**, and to synchronize the properties and bookings, visit **[Properties and Bookings Synchronization with PMS](https://qloapps.com/qloapps-channel-manager/#section-53)**.

For a detailed guide, visit the **[Connection with PMS](https://qloapps.com/qloapps-channel-manager/#section-40)** documentation.

**Once you are connected with QloApps Channel Manager then you can easily manage your properties connected with OTA's like Booking.com, Expedia, Airbnb, Agoda, Google Hotels, and more.**

After the connection, the **Channel Manager** page shows the list of **Channel Manager Bookings**, i.e. all the bookings created by the QloApps Channel Manager, with the **Id order**, **Channel**, **Order total**, **Received amount** and **Created on** of each booking. Click **View Order Detail** to open the order.

To know how the bookings are listed, filtered and created in the QloApps Channel Manager, visit the **[Bookings](https://qloapps.com/qloapps-channel-manager/#section-54)** and **[How to create a booking in the QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-55)** guides.

![cm](./connected.jpeg)

## **Module configuration**

To open the settings, go to **Modules and Services > Manage Modules**, find **QloApps Channel Manager Connector** and click **Configure**.

![cm configuration](./configuration.png)

### Channel Manager API Credentials
Log in to your channel manager account, go to the account settings, generate your API credentials and enter them here.

- **API Client ID** : Enter the client ID from your channel manager account API credentials.
- **API Client Secret** : Enter the client secret from your channel manager account API credentials.
- **Save** : Click it to save the credentials. If the credentials are wrong, the message "Wrong credentials used." is shown.

### Cron job setting
For seamless syncing of availability from the PMS to the channel manager automatically, set the cron job shown in this section to run every minute on your server.

*Note: The cron jobs of other modules, like the Sitemap Generator and Google Hotel Connector, are managed with the [Cron Task Manager](/1.8.0/advance_parameter/cron_task_manager/).*

## **Resources**
- **Connection Process:** For detailed steps, visit the [Connection with PMS](https://qloapps.com/qloapps-channel-manager/#section-40) guide.
- **Channel Manager Features:** Explore detailed documentation on how the channel manager works and its full capabilities on the [QloApps Channel Manager](https://qloapps.com/qloapps-channel-manager/) page.
- **Add Property and Room Types:** To add your property and its room types in the channel manager, visit the **[How to Add Your Property in QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-20)** and **[How to add room types of property in QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-23)** guides. To create a rate plan, visit **[How to Create a Rate Plan for the Room Type?](https://qloapps.com/qloapps-channel-manager/#section-24)**.
- **Channels:** To add and synchronize a channel, visit the **[Process to Set Channels With QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-30)** guide.
- **Price and Inventory:** To update the rates and inventory, and to set restrictions such as Stop Sell, CTA (Close To Arrival) and CTD (Close to Departure), visit the **[Price And Inventory Management](https://qloapps.com/qloapps-channel-manager/#section-31)** guide.
- **Dashboard:** To know about the data and insights shown in the channel manager, visit the **[QloApps Channel Manager Dashboard](https://qloapps.com/qloapps-channel-manager/#section-7)** guide.
- **Logs:** To see the API logs of the price and availability feeds, the property details feeds and the booking feeds, visit the **[Logs](https://qloapps.com/qloapps-channel-manager/#section-56)** guide.
- **Account and Plan:** To create an account, visit **[Process of Account Creation for QloApps Channel Manager](https://qloapps.com/qloapps-channel-manager/#section-3)**. To upgrade the trial plan, visit **[How To Upgrade the Plan of QloApps Channel Manager?](https://qloapps.com/qloapps-channel-manager/#section-57)**. To know the limits of a property, visit **[Property Size Limits](https://qloapps.com/qloapps-channel-manager/#section-60)**.
