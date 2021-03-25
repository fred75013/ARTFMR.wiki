# Review Olivier 

Controllers :

### Admin :
- Rename cette méthode en «  compute_admin »
- Changer `if current_user.admin == false` en `if !current_user.admin`
https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/admin_controller.rb#L19

### ApplicationController :

https://github.com/fred75013/ARTFMR/blob/86395476ab6a947d74a10a2bed3b9057c2cd7d85/app/controllers/application_controller.rb#L11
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