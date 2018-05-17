`public static function addRefundDelivery($refund){
        try{
            $id = Db::table('order_goods')->where('id',$refund['lineId'])->value('orderId');
            $orderGoods = Db::table('order_goods')->where('id',$refund['lineId'])->where('isDelete',0)->find();
            $tmp = [
                'orderId'      => $id,
                'orderGoodsId' => $orderGoods['id'],
                'sku'          => empty($orderGoods['sku']) ? $orderGoods['outSku'] : $orderGoods['sku'],
                'goodsId'      => $orderGoods['goodsId'],
                'goodsName'    => $orderGoods['goodsName'],
                'quantity'     => $refund['quantity'],
                'amount'       => $refund['quantity']*$orderGoods['price'],
                'reason'       => $refund['reason'],
                'description'  => $refund['description'],
                'payType'      => $refund['payType'],
                'companyId'    => session('companyId'),
            ];
            switch($refund['payType']){
                case '补偿给客户':
                    $tmp['toCustomer'] = $refund['payMoney'];
                    break;
                case '补偿给公司':
                    $tmp['toCompany'] = $refund['payMoney'];
                    break;
            }
            Db::table('refund_delivery')->insert($tmp);
        }
        catch(\Exception $e){
            throw new \Exception("创建退款单失败：".$e->getMessage());
        }
    }`