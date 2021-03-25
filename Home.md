# Review Olivier 

Controllers :

### Admin :
- Rename cette méthode en «  compute_admin »
- Changer `if current_user.admin == false` en `if !current_user.admin`
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/admin_controller.rb#L19

### ApplicationController :

Ici votre méthode `renting_time_over?` est appellée partout dans le code. Ça n'est pas le bon emplacement ! Elle doit normalement être mise dans une cron task qui va tourner tous les jours à minuit par exemple mais je pense que c'est un peu trop compliqué pour vous pour le moment et vous avez pas le temps... Donc soit vous enlevez / commentez cette feature soit vous le laissez mais vous devez bien dire au jury que vous savez que ça ne se met pas du tout ici mais vous vouliez absolument sortir cette feature et que vous voulez la mettre dans une cron task à terme. Je pense que le mieux est de l'enlever mais à vous de voir ;)

pour ce qui est du `current_cart` cette méthode est utilisée



https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/application_controller.rb#L11

Utilisez les .where c'est beaucoup plus rapide et plus adapté ici
```
  def renting_time_over?
    OrderProduct.all.each do |order|
      next if order.end_date.nil?

      if order.end_date < Date.today
        order.product.update(status: "available")
      end
    end
  end
```

```
def renting_time_over?
  available_products = OrderProduct.where("? > date", :created_at, date: Date.today)
  available_products.update_all(status: "available")
end
```

Utilisez simplement un else ici
```
  def current_cart
    if session[:cart_id]
      cart = Cart.find_by(id: session[:cart_id])
      if user_signed_in?
        cart.update(user_id: current_user.id)
      end
      if cart.present?
        @current_cart = cart
      else
        session[:cart_id] = nil
      end
    end

    if session[:cart_id].nil?
      @current_cart = Cart.create
      session[:cart_id] = @current_cart.id
    end
  end
```
```
  def current_cart
    if session[:cart_id]
      cart = Cart.find_by(id: session[:cart_id])
      if user_signed_in?
        cart.update(user_id: current_user.id)
      end
      if cart.present?
        @current_cart = cart
      else
        session[:cart_id] = nil
      end
    else
      @current_cart = Cart.create
      session[:cart_id] = @current_cart.id
    end
  end
```

### Carts controller
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/carts_controller.rb#L3

`@cart = @current_cart`
Ça je veux le voir nulle part, vous pouvez virer ce code et simplement utiliser @current_cart dans la view, ça ne sert à rien de redéfinir cette valeur :)

même remarque dans le destroy

### Conversations
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/conversations_controller.rb#L10

pourquoi vous faites un if @conversion.nil? dans le create? Ce n'est pas toujours à nil ? (je vous laisse checker pour etre sur)

### Line product
oubliez pas de delete ça : https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/line_products_controller.rb#L5

passez cette ligne dans un before action please elle est utilisée dans le destroy aussi : https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/line_products_controller.rb#L31

`if @line_product.to_buy == true` ==> `if @line_product.to_buy`

Je vois des price en dur dans le code à 50 c'est normal ? :
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/line_products_controller.rb#L34

### Message controller

https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/messages_controller.rb#L4
ok pour un before action mais passez le dans une methode private et appellez juste le nom de cette métode en before action ;)

### orderproducts

petit before action pour cette ligne please
```
@order_product = OrderProduct.find(params[:id])
```

### Products controller
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/products_controller.rb#L45
vous écrivez une ligne dans le edit mais elle est déjà en before action, il faut la remove please

# MODELS

https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/models/cart.rb#L8
```
  def sub_total
    sum = 0
    line_products.each do |line_product|
      sum += line_product.price
    end
    sum
  end
```
on peut refacto un peut ça :
```
  def sub_total
    line_products.pluck(:price).sum
  end
```

### Vous avez des models sans aucun validates, je pense qu'il faut les faire, au moins le minimum ;)