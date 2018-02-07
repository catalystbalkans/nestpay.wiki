# Instalacija
`composer require catalystbalkans/nestpay`<br>
ili<br>
`{`<br>
`    "require": {`<br>
`        "catalystbalkans/nestpay": "~0.0.2"`<br>
`    }`
`}`<br>

# Upotreba

Informacije o karticama i test kartice su date u dokumentaciji banke. Definisati prvo setBank () metod. Ako ste u test okruženju, definisati setBank () metodu kao 'test'. U dokumentaciji koju je banka prosledila se nelaze podaci koji mogu da se iskoriste za metode kao što su clientId, storeKey, username, password.<br>

`use Omnipay\Omnipay;<br>`

`$gateway = Omnipay::create('Nestpay');`<br>
`$gateway->setBank('test');`<br>
`$gateway->setClientId('clientid');`<br>
`$gateway->setStoreKey('storekey');`<br>



