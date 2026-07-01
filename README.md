# CSharp-Fly
just a fly mod
using BepInEx;
using UnityEngine;
using GorillaLocomotion;

namespace FlyMod
{
    [BepInPlugin("com.yourname.flymod", "Fly Mod", "1.0.0")]
    public class FlyMod : BaseUnityPlugin
    {
        private bool isFlying = false;
        private float flySpeed = 10f;

        public void Update()
        {
            // Toggle flying on and off with the 'F' key
            if (Input.GetKeyDown(KeyCode.F))
            {
                isFlying = !isFlying;
            }

            if (isFlying && Player.Instance != null)
            {
                // Disable normal gravity
                Player.Instance.bodyCollider.attachedRigidbody.useGravity = !isFlying;

                // Move forward if holding the grip or W key
                if (Input.GetKey(KeyCode.W))
                {
                    Player.Instance.bodyCollider.transform.position += Player.Instance.bodyCollider.transform.forward * flySpeed * Time.deltaTime;
                }
            }
        }
    }
}
