# Refactoring Patterns

Common refactoring patterns for Rails code. Each shows a before/after example.
Read this file during Step 5 (Refactor) when looking for cleanup opportunities.

Remember: refactoring changes structure, not behavior. Run specs after each change.

---

## 1. Extract Method

Long methods → smaller focused methods.

**Before:**
```ruby
class OrdersController < ApplicationController
  def create
    @order = Order.new(order_params)
    @order.status = 'pending'
    @order.created_by = current_user.id

    if @order.save
      ActivityLog.create!(action: 'order_created', user: current_user, record: @order)
      OrderMailer.confirmation(@order).deliver_later
      redirect_to @order, notice: 'Order created.'
    else
      render :new, status: :unprocessable_entity
    end
  end
end
```

**After:**
```ruby
class OrdersController < ApplicationController
  def create
    @order = build_order

    if @order.save
      handle_successful_creation
      redirect_to @order, notice: 'Order created.'
    else
      render :new, status: :unprocessable_entity
    end
  end

  private

  def build_order
    Order.new(order_params).tap do |order|
      order.status = 'pending'
      order.created_by = current_user.id
    end
  end

  def handle_successful_creation
    ActivityLog.create!(action: 'order_created', user: current_user, record: @order)
    OrderMailer.confirmation(@order).deliver_later
  end
end
```

## 2. Simplify with Guard Clauses

Nested conditionals → early returns.

**Before:**
```ruby
def process(user)
  if user.present?
    if user.active?
      if user.subscription.present?
        user.subscription.renew
      else
        false
      end
    else
      false
    end
  else
    false
  end
end
```

**After:**
```ruby
def process(user)
  return false if user.blank?
  return false unless user.active?
  return false if user.subscription.blank?

  user.subscription.renew
end
```

## 3. Replace Magic Numbers with Constants

**Before:**
```ruby
class User < ApplicationRecord
  def trial_expired?
    created_at < 14.days.ago && !premium?
  end

  def can_create_projects?
    projects.count < 5 || premium?
  end

  def premium?
    membership_level >= 3
  end
end
```

**After:**
```ruby
class User < ApplicationRecord
  TRIAL_PERIOD_DAYS = 14
  FREE_PROJECT_LIMIT = 5
  PREMIUM_MEMBERSHIP_LEVEL = 3

  def trial_expired?
    created_at < TRIAL_PERIOD_DAYS.days.ago && !premium?
  end

  def can_create_projects?
    projects.count < FREE_PROJECT_LIMIT || premium?
  end

  def premium?
    membership_level >= PREMIUM_MEMBERSHIP_LEVEL
  end
end
```

## 4. Decompose Conditional

Complex boolean expressions → named predicate methods.

**Before:**
```ruby
def apply_discount(order)
  if order.total > 1000 && order.user.premium? && order.created_at > 1.day.ago
    order.apply_premium_discount
  elsif order.total > 500 && order.user.member?
    order.apply_member_discount
  end
end
```

**After:**
```ruby
def apply_discount(order)
  if eligible_for_premium_discount?(order)
    order.apply_premium_discount
  elsif eligible_for_member_discount?(order)
    order.apply_member_discount
  end
end

private

def eligible_for_premium_discount?(order)
  order.total > 1000 && order.user.premium? && order.created_at > 1.day.ago
end

def eligible_for_member_discount?(order)
  order.total > 500 && order.user.member?
end
```

## 5. Remove Duplication (DRY)

**Before:**
```ruby
class ProjectPolicy < ApplicationPolicy
  def update?
    user.admin? || (record.user_id == user.id && record.status == 'draft')
  end

  def destroy?
    user.admin? || (record.user_id == user.id && record.status == 'draft')
  end

  def publish?
    user.admin? || (record.user_id == user.id && record.status == 'draft')
  end
end
```

**After:**
```ruby
class ProjectPolicy < ApplicationPolicy
  def update?
    admin_or_draft_owner?
  end

  def destroy?
    admin_or_draft_owner?
  end

  def publish?
    admin_or_draft_owner?
  end

  private

  def admin_or_draft_owner?
    user.admin? || draft_owner?
  end

  def draft_owner?
    record.user_id == user.id && record.status == 'draft'
  end
end
```

## 6. Extract Service from Fat Model

Move business logic out of ActiveRecord models into service objects.

**Before:**
```ruby
class Order < ApplicationRecord
  after_create :send_confirmation
  after_create :update_inventory
  after_create :enqueue_fulfillment

  def process_payment(payment_method)
    # 40 lines of payment logic
  end

  def calculate_shipping
    # 25 lines of shipping logic
  end

  private

  def send_confirmation
    OrderMailer.confirmation(self).deliver_later
  end

  def update_inventory
    line_items.each { |item| item.product.decrement!(:stock, item.quantity) }
  end

  def enqueue_fulfillment
    FulfillmentJob.perform_async(id)
  end
end
```

**After:**
```ruby
# app/models/order.rb — just data and associations
class Order < ApplicationRecord
  belongs_to :user
  has_many :line_items

  validates :status, presence: true
end

# app/services/create_order_service.rb
class CreateOrderService < ApplicationService
  def initialize(params:, user:)
    @params = params
    @user = user
  end

  def call
    Order.transaction do
      order = Order.create!(@params.merge(user: @user, status: 'pending'))
      OrderMailer.confirmation(order).deliver_later
      UpdateInventoryService.call(order: order)
      FulfillmentJob.perform_async(order.id)
      order
    end
  end
end
```

## 7. Introduce Parameter Object

Long parameter lists → a single object.

**Before:**
```ruby
class ReportService < ApplicationService
  def initialize(start_date:, end_date:, user_id:, format:, include_details:, sort_by:)
    @start_date = start_date
    @end_date = end_date
    @user_id = user_id
    @format = format
    @include_details = include_details
    @sort_by = sort_by
  end
end
```

**After:**
```ruby
ReportParams = Data.define(:start_date, :end_date, :user_id, :format, :include_details, :sort_by) do
  def initialize(format: 'pdf', include_details: false, sort_by: 'created_at', **)
    super
  end
end

class ReportService < ApplicationService
  def initialize(params:)
    @params = params
  end

  def call
    # access @params.start_date, @params.format, etc.
  end
end
```
