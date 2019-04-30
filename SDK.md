# Basic Integraion

Add the Buttons
Add GlobalPoints Button to your website. This integration guide helps you:

* Render a click-able set of GlobalPoints Button
* Set up a transaction and immediately capture the funds into your account
* Test the button and take it live on your site

**Note:** This integration uses the GlobalPoints JavaScript SDK

## Add the GlobalPoints script to your web page
Add the GlobalPoints script to your web page, then add your merchant_id to the script tag:
```html
<!DOCTYPE html>

<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
</head>

<body>
  <script
    src="http://landing.globalpoints.io/sdk/js?merchant_id=MERCHANT_ID">
  </script>
</body>
```
Make sure you:
* Add the `<!DOCTYPE html>` tag for optimal browser compatibility.
* Add the `<meta http-equiv="X-UA-Compatible" content="IE=edge" />` meta tag to the page for optimal Internet Explorer compatibility.
* Add the `<meta name="viewport" content="width=device-width, initial-scale=1">` tag to the page to ensure optimal rendering on mobile devices.

**Important:** MERCANT_ID is an important parameter. If it is missing, the script will not load.

## Render the GlobalPoints Button
Next, render the GlobalPoints Button to a container element on your page:

```html
<body>
  <script
    src="http://landing.globalpoints.io/sdk/js?merchant_id=MERCHANT_ID">
  </script>

  <div id="globalpoints-button-container"></div>

  <script>
    gp.Button().render('#globalpoints-button-container');
  </script>
</body>
```

## Set up the transaction
Next, implement the createOrder function, which is called when the buyer clicks the GlobalPoints button. This step:
```html
  <script>
    gp.Button({
      createOrder: function(data, actions) {
         return {
            amount: 50
         }
      }
    }).render('#globalpoints-button-container');
  </script>
```
Where, `amount` - the price of the transaction

## Capture the Transaction
Next, implement the `onApprove` function, which is called after the buyer approves the transaction on landing.globalpoints.com. This function:
```html
  <script>
    gp.Button({
      createOrder: function(data, actions) {
         return {
            amount: 50
         }
      },
      onApprove: function(data) {
         alert('Transaction_ID: ' + data.id + "\n Status: " + data.status );
         console.log('data after Pay Now', data)
      }
    }).render('#globalpoints-button-container');
  </script>
```
* The method is triggered after the completion / failure of the transaction. The data object contains all the information about current transaction.
* Shows a message to the buyer to let them know the transaction is successful.