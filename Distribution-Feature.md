## Description

The **Distribution feature** is an integrated tool within the Incoming Documents Form, providing users with the ability to proportionally distribute certified goods across multiple stores.

![nome](https://github.com/DRainBBC/Semnatura/assets/148052708/5ebdbb6f-061f-4bc4-838e-20362c91f793)

## Usage

Accessing the **Distribution** button at the top of the Incoming Documents Form. 

Selecting the distribution type:

- **Distribution** : Allows the user to select the percentage for each store based on product family.

![nome]()

- **General Distribution** : Distributes all goods proportionally across all stores, regardless of product family.

After setting the percentages, the user presses the `OK` button, opening the Distributions Form.

In the Distributions Form, the user will find two gridviews:

- The **left grid** displays products grouped by family and subfamily, along with the Sum of distributed quantity.

- The **right grid** shows quantities for each store for the product selected in the left grid.

- The user can manually adjust the quantities for each store in the right grid.
 If the distributed quantity exceeds the initial quantity, the corresponding row in the left grid will be highlighted in red.

After selecting one or more products from the gridview on the left side, the user have the option to redistribute the selected products by adjusting their percentages. The user can do this by pressing the "**Distribution**" button again, but the user won't be able to select a different distribution than the one chosen in the Incoming Documents form.

After the user verifies the accuracy of the distribution, they can press the **Generate Picking Lists** button located next to the `Distribute` button. A pop-up will appear showing the quantity for each store.

Upon confirmation, picking lists will be generated for each store, and the Distribution Form will be closed.
